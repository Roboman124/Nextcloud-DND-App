<template>
  <div class="room">
    <div class="topbar">
      <button class="topbar-btn back" @click="$router.push('/')">
        <span>←</span> Campaigns
      </button>
      <span class="scene-title">{{ scene?.name }}</span>
      <span class="kind-badge">{{ mode === '3d' ? '3D' : '2D' }}</span>
      <span class="spacer" />
      <span v-if="party.length" class="party-pill" :title="party.join(', ')">
        👥 {{ party.length }}
      </span>
      <button class="topbar-btn save" :disabled="saving" @click="saveScene">
        {{ saving ? 'Saving…' : (saved ? '✓ Saved' : '💾 Save') }}
      </button>
      <button class="topbar-btn" :class="{on: showInit}" @click="showInit = !showInit">⚔ Initiative</button>
    </div>

    <div class="surface">
      <div ref="stage2d" class="stage2d" v-show="mode==='2d'" />
      <canvas ref="canvas3d" class="canvas3d" v-show="mode==='3d'" />

      <!-- Toolbar -->
      <div class="tools">
        <button
          v-for="t in toolList" :key="t.id"
          :class="{tool: true, on: activeTool === t.id}"
          :title="t.name"
          @click="activate(t.id)">{{ icon(t.id) }}</button>
        <div class="tool-divider" />
        <button class="tool" :class="{on: showAssets}" title="Assets" @click="showAssets = !showAssets">📂</button>
        <button v-if="role === 'gm'" class="tool" :class="{on: showDM}" title="DM Controls" @click="showDM = !showDM">🛠</button>
        <div class="tool-divider" />
        <button class="tool" :class="{on: snapEnabled}" :title="snapEnabled ? 'Snap to grid (on)' : 'Free movement (snap off)'" @click="toggleSnap">
          {{ snapEnabled ? '🧲' : '✥' }}
        </button>
      </div>

      <!-- Hint bar -->
      <div class="hint-bar">
        <span v-if="mode === '3d'">Right-click drag: orbit · Scroll: zoom · Left-click: {{ activeTool }}<span v-if="role === 'gm'"> · Double-click a token: edit HP</span></span>
        <span v-else>Right-click drag: pan · Scroll: zoom · Left-click: {{ activeTool }}<span v-if="role === 'gm'"> · Double-click a token: edit HP</span></span>
      </div>

      <!-- Contextual controls for the active tool -->
      <div v-if="activeTool === 'measure'" class="tool-options">
        <span class="opt-label">Mode</span>
        <button v-for="m in ['ruler','permanent','movement']" :key="m"
          :class="{on: measureMode===m}" @click="setMeasureMode(m)">{{ m }}</button>
        <span class="opt-sep" />
        <span class="opt-label">Type</span>
        <button v-for="t in ['euclidean','chessboard','alternating','manhattan']" :key="t"
          :class="{on: measureType===t}" @click="setMeasureType(t)" :title="t">{{ t.slice(0,4) }}</button>
        <span class="opt-sep" />
        <span class="opt-label">Units</span>
        <button :class="{on: measureUnit==='ft'}" @click="setMeasureUnit('ft')">ft</button>
        <button :class="{on: measureUnit==='m'}" @click="setMeasureUnit('m')">m</button>
        <span v-if="measureMode === 'permanent'" class="opt-sep" />
        <button v-if="measureMode === 'permanent'" class="danger" @click="clearMeasurements" title="Remove your permanent rulers">Clear</button>
        <span class="opt-hint" v-if="measureMode === 'permanent'">right-click a ruler to delete</span>
      </div>
      <div v-else-if="activeTool === 'aoe'" class="tool-options">
        <span class="opt-label">Shape</span>
        <button v-for="s in ['circle','square','cone','line']" :key="s"
          :class="{on: aoeShape===s}" @click="setAoeShape(s)">{{ s }}</button>
        <span class="opt-sep" />
        <button class="danger" @click="clearAoe" title="Remove all your AoE templates">Clear</button>
        <span class="opt-hint">right-click a template to delete</span>
      </div>
      <div v-else-if="activeTool === 'build'" class="tool-options build-palette">
        <span class="opt-label">Block</span>
        <button v-for="s in ['box','cylinder','sphere','cone','ramp']" :key="s"
          :class="{on: buildShape===s}" @click="setBuildShape(s)">{{ s }}</button>
        <span class="opt-sep" />
        <label class="opt-label">Colour <input type="color" v-model="buildColor" @change="setBuildColor" class="build-color" /></label>
        <span class="opt-sep" />
        <label class="opt-label">H<input type="range" min="0.25" max="6" step="0.25" v-model.number="buildHeight" @input="setBuildSize" class="build-range" />{{ buildHeight }}</label>
        <span class="opt-hint">left-click place · right-click delete</span>
      </div>
      <div v-else-if="activeTool === 'draw'" class="tool-options">
        <span class="opt-label">Mode</span>
        <button v-for="s in ['pen','marker','line','rect','ellipse','triangle','hexagon','polygon','text']" :key="s"
          :class="{on: drawSub===s}" @click="setDrawSub(s)">{{ s }}</button>
        <span class="opt-sep" />
        <label class="opt-label">Stroke <input type="color" v-model="drawColor" @change="setDrawColor" class="build-color" /></label>
        <label class="opt-label">Fill <input type="color" v-model="drawFill" @change="setDrawFill" class="build-color" /></label>
        <span class="opt-sep" />
        <label class="opt-label">W<input type="range" min="1" max="20" step="1" v-model.number="drawWidth" @input="setDrawWidth" class="build-range" />{{ drawWidth }}</label>
        <span class="opt-hint" v-if="drawSub === 'polygon'">click to add points · double-click to close</span>
      </div>
      <div v-else-if="activeTool === 'fog'" class="tool-options">
        <span class="opt-label">Fog</span>
        <button v-for="s in ['brush','eraser','rect','circle','polygon']" :key="s"
          :class="{on: fogSub===s}" @click="setFogSub(s)">{{ s }}</button>
        <span class="opt-sep" />
        <label class="opt-label" title="Cut: subtract from existing fog (reveal)">Cut<input type="checkbox" v-model="fogCut" @change="setFogCut" class="fog-check" /></label>
        <span class="opt-sep" />
        <label class="opt-label">Colour <input type="color" v-model="fogColor" @change="setFogColor" class="build-color" /></label>
        <span class="opt-sep" />
        <button :class="{on: fogPreview}" @click="toggleFogPreview" title="See the player's view">{{ fogPreview ? '👁 Preview' : '👁‍🗨 Preview' }}</button>
        <button class="danger" @click="fogRevealAll" title="Reveal the whole map">Reveal all</button>
        <button @click="fogHideAll" title="Hide the whole map">Hide all</button>
        <span class="opt-hint" v-if="fogSub === 'polygon'">click to add points · double-click to close</span>
        <span class="opt-hint" v-else>GM only</span>
      </div>

      <!-- Selected-token controls (3D rooms): rotate, scale, delete -->
      <div v-if="mode === '3d' && selectedToken" class="tool-options token-options">
        <span class="opt-label">{{ selectedToken.label || 'Model' }}</span>
        <span class="opt-sep" />
        <button :disabled="!canEditToken" @click="rotateSelected(-45)" title="Rotate 45° left">⟲</button>
        <button :disabled="!canEditToken" @click="rotateSelected(45)" title="Rotate 45° right">⟳</button>
        <span class="opt-sep" />
        <span class="opt-label">Size</span>
        <button :disabled="!canEditToken" @click="scaleSelected(-0.25)" title="Smaller">−</button>
        <button :disabled="!canEditToken" @click="scaleSelected(0.25)" title="Bigger">+</button>
        <span class="opt-sep" />
        <button :disabled="!canDuplicateToken" @click="duplicateSelected" title="Duplicate this token">⧉</button>
        <button :disabled="!canDeleteToken" class="danger" @click="deleteSelected" title="Delete this token">🗑</button>
        <button @click="clearSelection" title="Deselect">✕</button>
      </div>

      <!-- Selected token (2D): size in grid squares with − and +, duplicate,
           delete. Size is a grid multiplier, so it follows the scene's grid. -->
      <div v-if="mode === '2d' && selectedToken" class="tool-options token-options">
        <span class="opt-label">{{ selectedToken.label || 'Token' }}</span>
        <span class="opt-sep" />
        <span class="opt-label">Size</span>
        <button :disabled="!canEditToken" @click="resizeSelected(-1)" title="Smaller">−</button>
        <button :disabled="!canEditToken" @click="resizeSelected(1)" title="Bigger">+</button>
        <span class="opt-sep" />
        <button :disabled="!canDuplicateToken" @click="duplicateSelected" title="Duplicate this token">⧉</button>
        <button :disabled="!canDeleteToken" class="danger" @click="deleteSelected" title="Delete this token">🗑</button>
        <button @click="clearSelection" title="Deselect">✕</button>
      </div>

      <!-- Transient toast (model load errors etc.) -->
      <div v-if="toast" class="toast">{{ toast }}</div>

      <!-- Measurement label (screen space, follows the ruler midpoint) -->
      <div
        v-if="measureLabel"
        class="measure-label"
        :style="{ left: measureLabel.screenX + 'px', top: measureLabel.screenY + 'px' }">
        {{ measureLabel.label }}
      </div>

      <!-- Dice panel (consolidated: 2D viewport + 3D tray in one sidebar) -->
      <DicePanel :roller="diceRoller" :mode="mode" :remote="remoteDice" @roll="onDiceRoll" />

      <!-- Initiative tracker (built-in side panel) -->
      <InitiativeTracker
        v-if="showInit"
        :roller="diceRoller"
        :sync="sync"
        :scene2d="scene2d"
        :scene3d="scene3d"
        ref="initTracker"
        @close="showInit = false" />

      <!-- Asset picker -->
      <AssetPicker
        v-if="showAssets"
        :kind="mode"
        @close="showAssets = false"
        @setMap="onSetMap"
        @addMap="onAddMap"
        @addToken="onAddToken"
        @addModel="onAddModel"
      />

      <!-- DM control panel (GM only) -->
      <DMPanel
        v-if="showDM && role === 'gm'"
        :scene-name="scene?.name"
        :grid-config="gridConfig"
        :permissions="permissions"
        :players="roster"
        @rename="onRename"
        @grid="onGridChange"
        @layer="onLayerToggle"
        @perms="onPermsChange"
        @invite="onInvite"
        @remove-player="onRemovePlayer"
        @remind="onRemind"
        @clear-fog="fogRevealAll"
        @delete-scene="onDeleteScene" />

      <!-- GM health editor (double-click a token) -->
      <HealthEditor
        v-if="healthToken && role === 'gm'"
        :token="healthToken" :x="healthX" :y="healthY"
        @change="onHealthChange" @close="healthToken = null" />

      <!-- Rich text on canvas (HTML overlay layer) — sanitized on render:
           notes arrive over the room from other users' content. -->
      <div class="rich-text-layer">
        <div v-for="rt in richTexts" :key="rt.id" class="rich-text-item"
          :style="{ left: rt.screenX + 'px', top: rt.screenY + 'px', color: rt.color }"
          v-html="sanitizeRt(rt.html)"></div>
      </div>

      <!-- In-place rich text editor (text tool) -->
      <TextEditor
        v-if="textEditor"
        :x="textEditor.x" :y="textEditor.y" :color="drawColor"
        @commit="onTextCommit" @cancel="textEditor = null" />
    </div>
  </div>
</template>

<script>
import axios from '@nextcloud/axios';
import DOMPurify from 'dompurify';
import { generateUrl } from '../lib/url.js';
import { diffDoc, cloneDoc } from '../lib/docDiff.js';
import { loadState } from '@nextcloud/initial-state';
import DicePanel from '../components/DicePanel.vue';
import InitiativeTracker from '../components/InitiativeTracker.vue';
import AssetPicker from '../components/AssetPicker.vue';
import HealthEditor from '../components/HealthEditor.vue';
import DMPanel from '../components/DMPanel.vue';
import TextEditor from '../components/TextEditor.vue';

import { Scene2D } from '../engine/2d/Scene2D.js';
import { Scene3D } from '../engine/3d/Scene3D.js';
import { DiceRoller } from '../engine/3d/DiceRoller.js';
import { ToolManager } from '../tools/ToolManager.js';
import { Scene2DAdapter, Scene3DAdapter } from '../engine/SceneAdapter.js';
import { SyncClient } from '../engine/sync/SyncClient.js';

export default {
  name: 'Room',
  components: { DicePanel, InitiativeTracker, AssetPicker, HealthEditor, DMPanel, TextEditor },
  props: { campaignId: [String, Number], sceneId: [String, Number] },
  data() {
    return {
      scene: null, mode: '2d', activeTool: 'pointer', toolList: [],
      showInit: false, showAssets: false, showDM: false, selectedTokenId: null,
      diceRoller: null,
      roster: [],
      toast: null, measureUnit: 'ft', aoeShape: 'circle',
      party: [], saving: false, saved: false, remoteDice: null,
      measureLabel: null,
      snapEnabled: true,
      buildShape: 'box', buildColor: '#6b5d4f', buildHeight: 1,
      role: 'gm', drawSub: 'pen', drawColor: '#e0c068', drawWidth: 4, drawFill: '#e0c068',
      fogSub: 'brush', fogRadius: 36,
      measureMode: 'ruler', measureType: 'euclidean',
      gridConfig: { type: 'square', size: 70, lineWidth: 1, opacity: 1, lineStyle: 'solid', color: '#3a3228', feetPerSquare: 5 },
      permissions: { maps:{create:true,update:true,delete:true}, tokens:{create:true,update:true,delete:true,ownerOnly:false}, drawings:{create:true,update:true,delete:true}, fog:{create:true,update:true,delete:true} },
      fogSub: 'brush', fogRadius: 36, fogColor: '#0a0a0a', fogCut: false, fogPreview: false,
      textEditor: null, // {x, y} when open
      richTexts: [],     // [{id, x, y, html, text, color}] persisted overlays
      healthToken: null, healthX: 0, healthY: 0,
    };
  },
  watch: {
    showDM(v) { if (v && this.role === 'gm') this.loadRoster(); },
  },
  computed: {
    /** The live data of the selected token, or null. */
    selectedToken() {
      if (!this.selectedTokenId) return null;
      return this.engine?.tokens?.get(this.selectedTokenId)?.data || null;
    },
    /** GM bypasses; players follow the campaign's tokens permissions. */
    canEditToken() {
      const t = this.selectedToken;
      if (!t) return false;
      if (this.role === 'gm') return true;
      const p = this.permissions?.tokens || {};
      if (p.update === false) return false;
      if (p.ownerOnly && t.owner !== this.userId) return false;
      return true;
    },
    canDeleteToken() {
      const t = this.selectedToken;
      if (!t) return false;
      if (this.role === 'gm') return true;
      const p = this.permissions?.tokens || {};
      if (p.delete === false) return false;
      if (p.ownerOnly && t.owner !== this.userId) return false;
      return true;
    },
    /** A duplicate is a new token: it needs the layer's create permission. */
    canDuplicateToken() {
      if (!this.selectedToken) return false;
      if (this.role === 'gm') return true;
      const p = this.permissions?.tokens || {};
      return p.create !== false;
    },
  },
  async mounted() {
    this.userId = loadState('grimoire', 'userId', 'anon');
    // Token copy/paste state (non-reactive): the clipboard holds the copied
    // token's data; copies land on the first free grid square to the right.
    this._clipboard = null;
    window.addEventListener('keydown', this.onKeydown);
    const { data } = await axios.get(generateUrl(`/apps/grimoire/api/scenes/${this.sceneId}`));
    this.scene = data;
    this.mode = data.mode || '2d';

    // A room is 2D or 3D, chosen at scene creation and permanent. Exactly one
    // engine is instantiated; everything in this view works against
    // `this.engine` and `this.adapter`.
    this.adapters = {};
    const is3d = this.mode === '3d';
    this.THREE = await import('three');
    this.CANNON = await import('cannon-es');
    this.diceRoller = null;

    if (!is3d) {
      const Konva = (await import('konva')).default;
      this.scene2d = new Scene2D({
        Konva, container: this.$refs.stage2d, gridSize: 70,
        onChange: (c) => this.sync?.send(c),
      });
      this.engine = this.scene2d;
      this.adapters['2d'] = new Scene2DAdapter(this.scene2d, { THREE: this.THREE });
      this.adapter = this.adapters['2d'];
      // 2D rooms have no 3D table: the DicePanel builds its own private
      // physics viewport when the tray opens.
    } else {
      const { OrbitControls } = await import('three/addons/controls/OrbitControls.js');
      const { GLTFLoader } = await import('three/addons/loaders/GLTFLoader.js');
      this.scene3d = new Scene3D({
        THREE: this.THREE, CANNON: this.CANNON, GLTFLoader, OrbitControls,
        canvas: this.$refs.canvas3d,
      });
      this.engine = this.scene3d;
      this.adapters['3d'] = new Scene3DAdapter(this.scene3d, { THREE: this.THREE });
      this.adapter = this.adapters['3d'];
      // Dice roll on the actual table: share Scene3D's scene + physics world.
      this.diceRoller = new DiceRoller({
        THREE: this.THREE, CANNON: this.CANNON,
        scene: this.scene3d.scene, world: this.scene3d.world,
        onSettle: (r) => {
          const rolls = Array.isArray(r) ? r : [];
          const total = rolls.reduce((sum, d) => sum + (d.value || 0), 0);
          const notation = rolls.map((d) => d.type).join(' + ');
          this.sync?.send({ type: 'dice:result', payload: { rolls, total, notation } });
        },
      });
    }

    // Measurement labels render as a screen-space HTML overlay (works in both
    // kinds of room regardless of zoom/camera).
    this.adapter.onMeasure = (m) => { this.measureLabel = m; };
    // Grab-tool clicks report the selected token so the rotate/scale/delete
    // bar can show (3D rooms).
    this.adapter.onSelectToken = (id) => { this.selectedTokenId = id; };

    await this.connectSync();
    this.hydrate(data.data);
    this.applyMode();
    this.loop();
    window.addEventListener('resize', this.resize);
  },
  beforeUnmount() {
    this.sync?.disconnect();
    cancelAnimationFrame(this._raf);
    window.removeEventListener('resize', this.resize);
    window.removeEventListener('keydown', this.onKeydown);
  },
  methods: {
    icon(id) {
      return { pointer: '➤', grab: '✋', measure: '📏', aoe: '✸', build: '🧱', draw: '✏️', fog: '🌫' }[id] || '•';
    },

    /**
     * Rich text is user content and can arrive from ANY member of the room
     * or from a previously-persisted note — everything is sanitized before
     * rendering
     * and before it is kept locally. DOMPurify's default profile strips
     * scripts, event handlers and javascript:/data: URLs; the editor's
     * formatting vocabulary (headings/colour/lists/links) survives.
     */
    sanitizeRt(html) {
      if (typeof html !== 'string' || !html) return '';
      return DOMPurify.sanitize(html);
    },

    /** Keep a rich text note — sanitized at entry (render sanitizes too). */
    _pushRichText(p) {
      if (this.richTexts.some((r) => r.id === p.id)) return;
      this.richTexts.push({ ...p, html: this.sanitizeRt(p.html) });
      this.projectRichTexts();
    },

    hydrate(doc) {
      if (!doc) return;
      // Pristine copy of the loaded document: saves diff against this so they
      // carry only what changed here (see lib/docDiff.js).
      this._baseDoc = cloneDoc(doc);
      if (this.mode === '2d') {
        // The scene's grid must be in effect BEFORE any token hydrates: token
        // size is a grid multiplier, so tokens created before the saved grid
        // config loads render at the default 70 px — which made a scene's
        // tokens change size between creation and a later reload.
        if (doc.gridConfig) {
          this.gridConfig = doc.gridConfig;
          this.scene2d.setGridConfig?.(doc.gridConfig);
        }
        if (doc.mapUrl) this._loadMap(doc.mapUrl);
        // Additional maps (multi-floor): reload each beyond the first.
        for (const m of (doc.maps || []).slice(1)) {
          this.scene2d.addMap(m.url, m);
        }
        for (const t of doc.tokens || []) {
          this.scene2d.upsertToken(t);
        }
        // Replay fog (2D-only persisted layer).
        for (const s of doc.fog || []) {
          if (s.tool === 'cover') this.scene2d.hideAll();
          else this.scene2d.applyFogStroke(s);
        }
        for (const d of doc.drawings || []) {
          if (d.points) this.scene2d._addLine?.(d);
          else if (d.shape) this.scene2d._addShape?.(d);
          else if (d.text && d.html) this._pushRichText(d);
          else if (d.text) this.scene2d._addText?.(d);
        }
        this.projectRichTexts();
        for (const ms of doc.measurements || []) this.scene2d.applyMeasurement?.(ms);
      } else {
        if (doc.mapUrl) this._loadMap(doc.mapUrl);
        for (const t of doc.tokens || []) this.scene3d.upsertToken(this._migrateToken(t));
        for (const b of doc.blocks || []) this.scene3d.addBlock?.(b);
        for (const ms of doc.measurements || []) this.scene3d.addMeasurement?.(ms);
        for (const s of doc.fog || []) {
          if (s.tool === 'cover') this.scene3d.hideAll();
          else if (s.kind) this.scene3d.applyFogShape?.(s);
          else this.scene3d.applyFogStroke?.(s);
        }
        for (const d of doc.drawings || []) {
          if (d.text && d.html) this.richTexts.push({ ...d });
          else if (d.text) this.scene3d._addText?.(d);
          else if (d.points) this.scene3d._addLine?.(d);
          else if (d.shape) this.scene3d._addShape?.(d);
        }
        this.projectRichTexts();
      }
    },

    /**
     * Best-effort upgrade of tokens saved by the old dual-mode rooms. Those
     * saves kept positions mixed: 2D pixels in x/y (70px per square) and 3D
     * world units in z, whichever the last save's merge produced. Native 3D
     * tokens carry x/z world units and y = height.
     */
    _migrateToken(t) {
      if (this.mode !== '3d') return t;
      const clean = (t.url || '').split('?')[0].toLowerCase();
      const kind = t.kind || (/\.(glb|gltf)$/.test(clean) ? 'model' : 'primitive');
      if (typeof t.z === 'number') {
        // Mixed old saves: x is still 2D pixels when it's implausibly large for
        // a 40-unit table — rescale those to world units.
        const x = Math.abs(t.x) > 50 ? t.x / 70 : t.x;
        return { ...t, kind, x, z: t.z, y: t.y ?? t.h ?? 0 };
      }
      // Pure 2D-pixel legacy token.
      const g = 70;
      return { ...t, kind, x: (t.x || 0) / g, z: (t.y || 0) / g, y: t.h || 0 };
    },

    /** Load the room's map into its engine, surfacing load errors. */
    _loadMap(url) {
      if (!url) return;
      const p = this.mode === '2d' ? this.scene2d.setMap(url) : this.scene3d.setMapTexture(url);
      Promise.resolve(p).catch(() => this._notify(`Map failed to load: ${url}`));
    },

    /** Persist the room's scene. The doc is its engine's serialize() output. */
    async saveScene() {
      this.saving = true;
      try {
        let doc;
        if (this.mode === '2d') {
          const s2 = this.scene2d.serialize();
          doc = {
            ...s2,
            // Rich text overlays live outside Konva — merge them into drawings.
            drawings: [...(s2.drawings || []), ...this.richTexts.map((r) => ({ id: r.id, x: r.x, y: r.y, html: r.html, text: r.text, color: r.color }))],
          };
        } else {
          doc = this.scene3d.serialize();
        }
        // A save carries what CHANGED here, not the whole document: merging a
        // full copy is how a client that hasn't seen the latest changes
        // silently rolls them back (lost updates). The server merges this
        // patch item-by-item under the campaign's permission table.
        const patch = diffDoc(this._baseDoc || {}, doc);
        await axios.put(generateUrl(`/apps/grimoire/api/scenes/${this.sceneId}`), {
          name: this.scene?.name,
          patch,
        });
        this._baseDoc = cloneDoc(doc);
        this.saved = true;
        setTimeout(() => { this.saved = false; }, 2500);
      } catch (e) {
        // eslint-disable-next-line no-console
        console.error('[grimoire] save failed', e);
        this._notify('Save failed — check you have access to this scene.');
      } finally {
        this.saving = false;
      }
    },

    async connectSync() {
      try {
        const { data } = await axios.post(
          generateUrl(`/apps/grimoire/api/scenes/${this.sceneId}/room-token`));
        this.sync = new SyncClient({
          sceneId: this.sceneId,
          userId: this.userId,
          // Engine code must not hardcode Nextcloud URL shapes: build the
          // room endpoints webroot-aware (works in subdirectory installs).
          apiUrl: (p) => generateUrl(p),
          onMessage: (m) => this.onRemote(m),
          onPresence: (players) => { this.party = players || []; },
          onDenied: (status) => this.onSyncDenied(status),
          onAck: (msg, seq) => this.onSendAck(msg, seq),
        });
        // Local-edit bookkeeping for the receive-side rules in onRemote: every
        // token message we send stamps its id (pointer capture), records the
        // exact payload (echo staleness) and, once acked, its server seq
        // (conflict resolution against remote edits).
        const rawSend = this.sync.send.bind(this.sync);
        this._localTouch = this._localTouch || new Map();
        this._localSeq = this._localSeq || new Map();
        this._localLatest = this._localLatest || new Map();
        this.sync.send = (msg) => {
          const id = msg?.payload?.id;
          if (id && typeof id === 'string' && String(msg.type || '').startsWith('token:')) {
            this._localTouch.set(id, Date.now());
            this._localLatest.set(id, JSON.stringify(msg.payload));
          }
          return rawSend(msg);
        };
        this.sync.connect();
        if (data.role) this.role = data.role;
        if (data.permissions) {
          this.permissions = data.permissions;
          this.applyPermissionGating();
        }
        if (data.syncBackend === 'none') {
          this._notify('Multiplayer needs a memory cache (Redis/APCu) configured in Nextcloud — running local-only for now.');
        }
      } catch (e) {
        // Handshake failed (missing endpoint or access denied) — local-only.
        // eslint-disable-next-line no-console
        console.warn('[grimoire] sync unavailable, running local-only', e);
      }
    },

    /** Apply a remote change. A room only ever runs one engine, so every 2D-
     * only message no-ops in 3D rooms and vice versa. */
    onRemote(m) {
      const own = m.from === this.userId;
      const isTokenMsg = typeof m.type === 'string' && m.type.startsWith('token:');
      // Own messages aren't echoed back (below) — except token ops. Those are
      // idempotent by id and applying them in arrival (sequence) order is what
      // makes both clients converge when several people edit one token: each
      // side used to keep only the OTHER's final move and the views ended up
      // swapped.
      if (own && !isTokenMsg) return;
      const p = m.payload || {};
      if (isTokenMsg && p.id) {
        // Local capture: while the pointer is held down on a token we just
        // edited, remote token ops for it are ignored — the dragger sees their
        // own hand, not a tug-of-war. The drag's own final move has the
        // highest seq and both sides settle on it.
        if (this._capturing(p.id)) return;
        const sig = JSON.stringify(p);
        if (own) {
          // An own echo is meaningful ONLY as a restore: if a stale remote
          // message briefly regressed the token, re-applying my latest local
          // edit undoes it. Any other own echo is by definition an OLDER edit
          // of mine (messages arrive in sequence order) and applying it would
          // regress state — a save in that window used to persist a lost
          // rotate/scale step. The payload round-trips unchanged, so equality
          // against the recorded latest edit is exact and clock-free.
          if (this._localLatest?.get(p.id) !== sig) return;
          this._localLatest.delete(p.id);
        } else if ((this._localSeq?.get(p.id) || 0) > (Number(m.seq) || 0)) {
          // Superseded: my own newer edit for this token already replaced what
          // this message describes (each push acks its server-assigned seq).
          return;
        }
      }

      if (m.type === 'token:move') {
        // Positional payload — merge so the token keeps its identity fields
        // (kind/url/label); a bare upsert would gut it on the next save.
        this.scene2d?.applyRemote(m);
        const cur = this.scene3d?.tokens.get(p.id)?.data;
        if (cur) this.scene3d.upsertToken({ ...cur, ...p });
      }
      if (m.type === 'token:upsert') {
        this.scene2d?.applyRemote(m);
        this.scene3d?.upsertToken(this._migrateToken(p));
      }
      if (m.type === 'token:remove') {
        this.scene2d?.removeToken(p.id);
        this.scene3d?.removeToken(p.id);
        if (p.id === this.selectedTokenId) this.clearSelection();
      }
      if (m.type === 'token:hp') {
        this.scene2d?.updateHp?.(p.id, p.hp);
        this.scene3d?.updateHp?.(p.id, p.hp);
        if (this.healthToken?.id === p.id) this.healthToken.hp = p.hp;
      }

      if (m.type === 'map:set') this._loadMap(p.url);
      if (m.type === 'map:add') this.scene2d?.addMap(p.url, p);
      if (m.type === 'map:move') {
        const node = this.scene2d?.layers?.map?.findOne?.('#' + p.id);
        if (node) { node.position({ x: p.x, y: p.y }); this.scene2d.layers.map.batchDraw(); }
      }
      if (m.type === 'map:scale') {
        const node = this.scene2d?.layers?.map?.findOne?.('#' + p.id);
        if (node) { node.scale({ x: p.scale, y: p.scale }); this.scene2d.layers.map.batchDraw(); }
      }
      if (m.type === 'map:remove') this.scene2d?.removeMap(p.id);

      // AoE: each mode's adapter takes position in its own units; radius is
      // in grid squares in both. Remote AoE used to be 3D-only.
      if (m.type === 'aoe:set') {
        this.adapters['3d']?.setAoE(p.id, { shape: p.shape, x: p.x, z: p.z ?? p.y, radius: p.radius, rotation: p.rotation });
        this.adapters['2d']?.setAoE(p.id, { shape: p.shape, x: p.x, z: p.z ?? p.y, radius: p.radius, rotation: p.rotation });
      }
      if (m.type === 'aoe:remove') {
        this.scene3d?.clearAoE?.(p.id);
        this.adapters['2d']?.removeAoE?.(p.id);
      }

      if (m.type === 'block:set') this.scene3d?.addBlock(p);
      if (m.type === 'block:remove') this.scene3d?.removeBlock(p.id);

      if (m.type === 'fog:stroke') { this.scene2d?.applyFogStroke(p); this.scene3d?.applyFogStroke(p); }
      if (m.type === 'fog:shape') { this.scene2d?.applyFogShape(p); this.scene3d?.applyFogShape(p); }
      if (m.type === 'fog:shape:remove') {
        const s2 = this.scene2d;
        const node = s2?.layers?.fog?.findOne?.('#' + p.id);
        if (node) { node.destroy(); s2.layers.fog.batchDraw(); }
        if (s2?.fogStrokes) s2.fogStrokes = s2.fogStrokes.filter((s) => s.id !== p.id);
        this.scene3d?.removeFogShape?.(p.id);
      }
      if (m.type === 'fog:clear') { this.scene2d?.clearFog(); this.scene3d?.clearFog(); }
      if (m.type === 'fog:hideall') { this.scene2d?.hideAll(); this.scene3d?.hideAll(); }

      if (m.type === 'draw:line') { this.scene2d?._addLine?.(p); this.scene3d?._addLine?.(p); }
      if (m.type === 'draw:shape') { this.scene2d?._addShape?.(p); this.scene3d?._addShape?.(p); }
      if (m.type === 'draw:text') {
        if (p.html) {
          // Rich text overlay (HTML).
          this._pushRichText(p);
          this.projectRichTexts();
        } else {
          // Plain text note (legacy / from older clients).
          this.scene2d?._addText?.(p);
          this.scene3d?._addText?.(p);
        }
      }

      // Remote pointers were broadcast but never rendered — handle them.
      if (m.type === 'pointer:show' || m.type === 'pointer:move') {
        this.adapter?.showPointer(p);
      }
      if (m.type === 'pointer:hide') this.adapter?.hidePointer();

      if (m.type === 'measure:add') {
        this.scene2d?.applyMeasurement?.(p);
        this.scene3d?.addMeasurement?.(p);
      }
      if (m.type === 'measure:remove') {
        this.scene2d?.removeMeasurement?.(p.id);
        this.scene3d?.clearMeasurement?.(p.id);
      }

      if (m.type === 'grid:config') {
        this.gridConfig = p;
        this.scene2d?.setGridConfig?.(p);
        const mt = this.tools?.tools?.get('measure');
        if (mt) mt.feetPerSquare = p.feetPerSquare || 5;
      }

      if (m.type === 'dice:result') {
        // Show other players' rolls in the dice panel.
        this.remoteDice = p;
        setTimeout(() => { if (this.remoteDice === p) this.remoteDice = null; }, 5000);
      }
      if (m.type === 'broadcast:initiative') {
        this.$refs.initTracker?.applyRemote?.(p);
      }
    },

    /** True while the local pointer is held down on a just-edited token. */
    _capturing(id) {
      return !!this._pointerDown && Date.now() - (this._localTouch?.get(id) || 0) < 1500;
    },

    /** Push ack: remember the server seq of each token edit this client made. */
    onSendAck(msg, seq) {
      const id = msg?.payload?.id;
      if (id && typeof id === 'string' && String(msg.type || '').startsWith('token:')) {
        this._localSeq.set(id, Math.max(this._localSeq.get(id) || 0, seq));
      }
    },

    /** The server refused to sync (removed from the roster, scene deleted). */
    onSyncDenied(status) {
      this._notify(status === 404
        ? 'This room is gone — it was deleted or closed.'
        : 'You no longer have access to this room.');
    },

    applyMode() {
      this.tools = new ToolManager(this.adapters[this.mode], { sync: this.sync });
      // Re-apply user tool preferences onto the fresh tool instances.
      this.tools.tools.get('measure')?.setUnit?.(this.measureUnit);
      this.tools.tools.get('measure')?.setMode?.(this.measureMode);
      this.tools.tools.get('measure')?.setMeasureType?.(this.measureType);
      this.tools.tools.get('aoe')?.setShape?.(this.aoeShape);
      const bt = this.tools.tools.get('build');
      if (bt) { bt.setShape(this.buildShape); bt.setColor(this.buildColor); bt.setSize({ h: this.buildHeight }); }
      const dt = this.tools.tools.get('draw');
      if (dt) { dt.setSub(this.drawSub); dt.setColor(this.drawColor); dt.setWidth(this.drawWidth); }
      const ft = this.tools.tools.get('fog');
      if (ft) { ft.setSub(this.fogSub); ft.setRadius(this.fogRadius); ft.setColor(this.fogColor); ft.setCut(this.fogCut); }
      // Hide GM-only tools (fog) from players.
      if (this.role !== 'gm') this.tools.tools.delete('fog');
      // Fresh tools don't inherit the scene's scale — re-apply it here
      // (hydrate runs before applyMode, so its tools lookup finds nothing).
      const mt2 = this.tools.tools.get('measure');
      if (mt2 && this.gridConfig) mt2.feetPerSquare = this.gridConfig.feetPerSquare || 5;
      this.toolList = this.tools.list();
      this.activeTool = this.tools.active?.id;
      this.applyPermissionGating();
      this.bindPointer();
      this.resize();
    },
    // The room kind is set at scene creation and never changes; there is no
    // mode toggle.
    activate(id) { this.tools.activate(id); this.activeTool = id; },

    // --- Selected-token edits (3D): rotate / scale / delete ---

    /** Live token data from the engine. The tokens Map isn't Vue-reactive, so
     * the `selectedToken` computed can go stale — edits must read fresh data,
     * otherwise repeated clicks all start from the same old value. */
    _liveSelected() {
      if (!this.selectedTokenId) return null;
      return this.engine?.tokens?.get(this.selectedTokenId)?.data || null;
    },
    rotateSelected(deg) {
      const t = this._liveSelected();
      if (!t) return;
      this._applyTokenEdit({ ...t, rotation: (t.rotation || 0) + (deg * Math.PI) / 180 });
    },
    scaleSelected(delta) {
      const t = this._liveSelected();
      if (!t) return;
      const scale = Math.min(4, Math.max(0.4, (t.scale || 1) + delta));
      this._applyTokenEdit({ ...t, scale });
    },
    /** Apply a token data edit locally + broadcast it (upsert merges by id). */
    _applyTokenEdit(data) {
      this.engine.upsertToken(data);
      this.sync?.send({ type: 'token:upsert', payload: data });
    },
    deleteSelected() {
      const t = this._liveSelected();
      if (!t) return;
      if (!window.confirm(`Delete "${t.label || 'this token'}"?`)) return;
      this.scene2d?.removeToken(t.id);
      this.engine.removeToken(t.id);
      this.sync?.send({ type: 'token:remove', payload: { id: t.id } });
      this.clearSelection();
    },
    clearSelection() {
      this.selectedTokenId = null;
      this.engine?.setSelectedToken?.(null);
    },

    /** 2D size edits — the token bar's − and +. Size is a grid multiplier; the
     * adapter rebuilds the shape at the new grid-scaled dimensions. */
    resizeSelected(step) {
      const t = this._liveSelected();
      if (!t) return;
      const size = Math.min(6, Math.max(0.5, (t.size || 1) + step));
      this._applyTokenEdit({ ...t, size });
    },

    /** Duplicate the selected token on the table (bar button and Ctrl/Cmd+C,
     * Ctrl/Cmd+V). Copies cascade one grid square per paste so a dozen copies
     * of the same token don't all land in one pile; each copy keeps the
     * original's look and label and is owned by its creator. */
    duplicateSelected() {
      const t = this._liveSelected();
      if (!t) return;
      this._clipboard = { ...t };
      this._spawnCopy(t);
    },
    copySelected() {
      const t = this._liveSelected();
      if (!t) return;
      this._clipboard = { ...t };
    },
    pasteFromClipboard() {
      if (this._clipboard) this._spawnCopy(this._clipboard);
    },
    _spawnCopy(src) {
      if (!src) return null;
      const owner = this.userId;
      const id = `tok_${Date.now().toString(36)}${Math.random().toString(36).slice(2, 6)}`;
      // Copies cascade to the right of the source, one grid square per copy,
      // and skip squares that already hold a token so a run of pastes spreads
      // into free space (and into the next row after a full row) instead of
      // piling up.
      const g = this.mode === '2d' ? (this.scene2d?.gridSize || 70) : 1;
      const sc = Math.round((src.x || 0) / g);
      const sr = this.mode === '2d' ? Math.round((src.y || 0) / g) : Math.round((src.z || 0) / g);
      const occupied = (col, row) => {
        for (const e of this.engine?.tokens?.values() || []) {
          const c = Math.round((e.data?.x ?? 0) / g);
          const r = this.mode === '2d' ? Math.round((e.data?.y ?? 0) / g) : Math.round((e.data?.z ?? 0) / g);
          if (c === sc + col && r === sr + row) return true;
        }
        return false;
      };
      let col = 1; let guard = 0;
      while (occupied(col, Math.floor((col - 1) / 7)) && guard++ < 28) col++;
      const row = Math.floor((col - 1) / 7);
      const copy = this.mode === '2d'
        ? { ...src, id, owner, x: (src.x || 0) + g * col, y: (src.y || 0) + g * row }
        : { ...src, id, owner, x: (src.x || 0) + col, z: (src.z || 0) + row };
      this.engine.upsertToken(copy);
      this.sync?.send({ type: 'token:upsert', payload: copy });
      return copy;
    },
    /** Ctrl/Cmd+C copies the selected token, Ctrl/Cmd+V pastes a duplicate. */
    onKeydown(e) {
      const key = (e.key || '').toLowerCase();
      if (!e.ctrlKey && !e.metaKey) return;
      const el = document.activeElement;
      const typing = el && (el.tagName === 'INPUT' || el.tagName === 'TEXTAREA' || el.isContentEditable);
      if (typing) return;
      if (key === 'c' && this.selectedToken) {
        this.copySelected();
        e.preventDefault();
      } else if (key === 'v' && this._clipboard && this.canDuplicateToken) {
        this._spawnCopy(this._clipboard);
        e.preventDefault();
      }
    },


    toggleSnap() {
      this.snapEnabled = !this.snapEnabled;
      const a2 = this.adapters['2d'];
      if (a2) a2.snapEnabled = this.snapEnabled;
      const a3 = this.adapters['3d'];
      if (a3) a3.snapEnabled = this.snapEnabled;
      if (this.scene2d) this.scene2d.snapEnabled = this.snapEnabled;
    },

    setMeasureUnit(u) {
      this.measureUnit = u;
      const t = this.tools.tools.get('measure');
      t?.setUnit?.(u);
    },
    setMeasureMode(m) {
      this.measureMode = m;
      this.tools.tools.get('measure')?.setMode?.(m);
    },
    setMeasureType(t) {
      this.measureType = t;
      this.tools.tools.get('measure')?.setMeasureType?.(t);
    },
    clearMeasurements() {
      this.tools.tools.get('measure')?.clearAll?.();
    },
    onGridChange(cfg) {
      this.gridConfig = cfg;
      this.scene2d?.setGridConfig?.(cfg);
      const mt = this.tools.tools.get('measure');
      if (mt) { mt.feetPerSquare = cfg.feetPerSquare || 5; }
      this.sync?.send({ type: 'grid:config', payload: cfg });
    },
    onLayerToggle({ layer, on }) {
      const s2 = this.scene2d;
      if (s2) {
        if (layer === 'grid') s2.layers.grid.visible(on);
        if (layer === 'drawings') s2.layers.drawings.visible(on);
        if (layer === 'fog') s2.layers.fog.visible(on);
        if (layer === 'fogPreview') {
          this.tools.tools.get('fog')?.togglePreview?.();
        }
        s2.stage.batchDraw();
      } else {
        // 3D rooms: the mapable layers are the fog plane (+ tools).
        if (layer === 'fog') this.scene3d?.setFogLayerVisible?.(on);
        if (layer === 'fogPreview') {
          this.tools.tools.get('fog')?.togglePreview?.();
        }
      }
    },
    async onRename(name) {
      this.scene.name = name;
      this.saveScene();
    },
    async onInvite(uid) {
      try {
        await axios.put(generateUrl(`/apps/grimoire/api/campaigns/${this.campaignId}/players`), { add: uid });
        await this.loadRoster();
      } catch (e) { this._notify('Could not invite player.'); }
    },
    async onRemovePlayer(uid) {
      try {
        await axios.put(generateUrl(`/apps/grimoire/api/campaigns/${this.campaignId}/players`), { remove: uid });
        await this.loadRoster();
      } catch (e) { this._notify('Could not remove player.'); }
    },
    async loadRoster() {
      try {
        const { data } = await axios.get(generateUrl(`/apps/grimoire/api/campaigns/${this.campaignId}/players`));
        this.roster = data;
      } catch { this.roster = []; }
    },
    async onRemind() {
      try {
        await axios.post(generateUrl(`/apps/grimoire/api/campaigns/${this.campaignId}/remind`), { message: 'Session starting soon!' });
        this._notify('Reminders sent.');
      } catch (e) { this._notify('Could not send reminders.'); }
    },
    async onDeleteScene() {
      if (!confirm('Delete this scene? This cannot be undone.')) return;
      try {
        await axios.delete(generateUrl(`/apps/grimoire/api/scenes/${this.sceneId}`));
        this.$router.push('/');
      } catch (e) { this._notify('Could not delete scene.'); }
    },
    async onPermsChange(perms) {
      this.permissions = perms;
      try {
        await axios.put(generateUrl(`/apps/grimoire/api/campaigns/${this.campaignId}/permissions`), { permissions: perms });
      } catch (e) {
        this._notify('Could not save permissions — server rejected them.');
      }
      this.applyPermissionGating();
    },
    /** Hide/disable tools the player isn't allowed to use. */
    applyPermissionGating() {
      if (!this.tools) return; // called from connectSync before tools exist
      if (this.role === 'gm') return; // GM bypasses
      const p = this.permissions || {};
      const can = (layer, action) => p[layer]?.[action] !== false;
      // Remove tools whose layer the player can't create with.
      if (!can('drawings', 'create')) this.tools.tools.delete('draw');
      if (!can('fog', 'create')) this.tools.tools.delete('fog');
      if (!can('maps', 'create')) this.tools.tools.delete('build');
      this.toolList = this.tools.list();
    },
    setAoeShape(s) {
      this.aoeShape = s;
      const t = this.tools.tools.get('aoe');
      t?.setShape?.(s);
    },
    clearAoe() {
      const t = this.tools.tools.get('aoe');
      t?.clearAll?.();
    },
    setBuildShape(s) { this.buildShape = s; this.tools.tools.get('build')?.setShape?.(s); },
    setBuildColor() { this.tools.tools.get('build')?.setColor?.(this.buildColor); },
    setBuildSize() {
      const t = this.tools.tools.get('build');
      t?.setSize?.({ h: this.buildHeight });
    },
    setDrawSub(s) {
      this.drawSub = s;
      this.tools.tools.get('draw')?.setSub?.(s);
    },
    setDrawColor() { this.tools.tools.get('draw')?.setColor?.(this.drawColor); },
    setDrawFill() {
      // Convert the hex fill picker to a translucent rgba so shapes aren't solid.
      const hex = this.drawFill;
      const r = parseInt(hex.slice(1, 3), 16), g = parseInt(hex.slice(3, 5), 16), b = parseInt(hex.slice(5, 7), 16);
      const fill = `rgba(${r},${g},${b},0.18)`;
      this.tools.tools.get('draw')?.setFill?.(fill);
    },
    setDrawWidth() { this.tools.tools.get('draw')?.setWidth?.(this.drawWidth); },
    setFogSub(s) {
      this.fogSub = s;
      this.tools.tools.get('fog')?.setSub?.(s);
    },
    setFogColor() { this.tools.tools.get('fog')?.setColor?.(this.fogColor); },
    setFogCut() { this.tools.tools.get('fog')?.setCut?.(this.fogCut); },
    toggleFogPreview() {
      this.fogPreview = this.tools.tools.get('fog')?.togglePreview?.() ?? !this.fogPreview;
    },
    fogRevealAll() { this.tools.tools.get('fog')?.revealAll?.(); },
    fogHideAll() { this.tools.tools.get('fog')?.hideAll?.(); },

    bindPointer() {
      const el = this.mode === '2d' ? this.$refs.stage2d : this.$refs.canvas3d;
      const adapter = this.adapters[this.mode];
      const world = (e) => adapter.worldPointFromEvent(this.mode === '2d' ? e : this.ndc(e));
      // The 2D adapter returns null until the stage has seen a pointer (the
      // first click of a session can land on the toolbar, not the canvas).
      const dispatch = (name, e) => {
        const w = world(e);
        if (!w) return null;
        this.tools.handle(name, w);
        return w;
      };
      // Only left-click (button 0) goes to tools; right-click is used for orbit/pan.
      el.onpointerdown = (e) => {
        if (e.button === 0) {
          this._pointerDown = true;
          // The text tool opens an in-place rich text editor instead of a
          // prompt; intercept it here so we get screen coords for the overlay.
          if (this.activeTool === 'draw' && this.drawSub === 'text') {
            this.openTextEditor(e);
            return;
          }
          dispatch('onPointerDown', e);
        }
      };
      el.onpointermove = (e) => { dispatch('onPointerMove', e); };
      // Window-level: a drag can be released outside the canvas and the tool
      // still has to finish, or it stays stuck mid-drag.
      window.onpointerup = (e) => {
        if (e.button === 0) {
          this._pointerDown = false;
          dispatch('onPointerUp', e);
        }
      };
      el.oncontextmenu = (e) => {
        e.preventDefault();
        // When the AoE or Build tool is active, right-click deletes the item
        // under the cursor. Otherwise right-click is left for camera orbit/pan.
        if (this.activeTool === 'aoe' || this.activeTool === 'build' || this.activeTool === 'measure') dispatch('onContext', e);
      };
      // GM double-click on a token opens the health editor.
      el.ondblclick = (e) => {
        if (e.button !== 0) return;
        const w = world(e);
        if (!w) return;
        // Fog polygon mode: double-click closes the polygon.
        if (this.activeTool === 'fog') {
          this.tools.handle('onDoubleClick', w);
          return;
        }
        // Draw polygon mode: double-click closes the polygon.
        if (this.activeTool === 'draw') {
          this.tools.handle('onDoubleClick', w);
          return;
        }
        if (this.role !== 'gm') return;
        const hit = this.adapters[this.mode].pickToken?.(w);
        if (!hit) return;
        this.openHealthEditor(hit.id, e);
      };
    },

    ndc(e) {
      const r = this.$refs.canvas3d.getBoundingClientRect();
      return {
        x: ((e.clientX - r.left) / r.width) * 2 - 1,
        y: -((e.clientY - r.top) / r.height) * 2 + 1,
      };
    },

    resize() {
      const el = this.mode === '2d' ? this.$refs.stage2d : this.$refs.canvas3d;
      const w = el?.parentElement?.clientWidth || el?.clientWidth || 800;
      const h = el?.parentElement?.clientHeight || el?.clientHeight || 600;
      this.scene2d?.resize(w, h);
      this.scene3d?.resize(w, h);
    },

    loop() {
      // Only the 3D engine has a render loop (the dice share its world). In
      // 2D rooms Konva draws on demand and the DicePanel runs its own loop.
      if (this.mode === '3d') {
        const dt = this.scene3d.render();
        this.diceRoller?.step(dt);
      }
      this.projectRichTexts();
      this._raf = requestAnimationFrame(this.loop);
    },

    // --- Asset picker handlers ---

    async onSetMap(url) {
      this._loadMap(url);
      this.sync?.send({ type: 'map:set', payload: { url } });
    },

    /** Add a second+ map to the scene (multi-floor / side-by-side). */
    async onAddMap(url) {
      const entry = await this.scene2d.addMap(url, { x: 200, y: 200 });
      this.sync?.send({ type: 'map:add', payload: entry });
    },

    async onAddToken(t) {
      const token = { ...t, owner: this.userId };
      await this.engine.upsertToken(this._migrateToken(token));
      this.sync?.send({ type: 'token:upsert', payload: token });
    },

    async onAddModel(t) {
      // Guard: if the chosen file is actually an image (not a glTF/GLB), treat
      // it as a flat image token instead of feeding it to the glTF loader
      // (which would fail trying to JSON-parse a PNG).
      const url = (t.url || '').toLowerCase().split('?')[0];
      const isImage = /\.(png|jpe?g|gif|webp|bmp|svg)$/.test(url);
      if (isImage) {
        this._notify('That looks like an image — added as a flat token. Use a .glb/.gltf file for a 3D model.');
        await this.onAddToken({ ...t, url: t.url });
        return;
      }
      const isModel = /\.(glb|gltf)$/.test(url);
      if (url && !isModel) {
        this._notify('Unrecognised model file — expected .glb or .gltf.');
      }
      if (!this.scene3d) {
        this._notify('3D models need a 3D room.');
        return;
      }
      this.scene3d.onModelError = (data, err) => {
        this._notify(`Model failed to load: ${err?.message || 'check the URL is a direct .glb/.gltf link'}`);
      };
      const token = { ...t, owner: this.userId };
      try {
        await this.scene3d.upsertToken({ ...token, kind: 'model' });
        this.sync?.send({ type: 'token:upsert', payload: token });
      } catch (err) {
        // eslint-disable-next-line no-console
        console.error('[grimoire] add model failed', err);
        this._notify(`Could not add model: ${err?.message || err}`);
      }
    },

    _notify(msg) {
      // Lightweight transient toast; replace with @nextcloud/dialogs later.
      // eslint-disable-next-line no-console
      console.warn('[grimoire]', msg);
      this.toast = msg;
      clearTimeout(this._toastTimer);
      this._toastTimer = setTimeout(() => { this.toast = null; }, 6000);
    },

    /** A roll from the dice panel — broadcast it to the room. */
    onDiceRoll(result) {
      this.sync?.send({ type: 'dice:result', payload: result });
    },

    // --- Health system (GM controls) ---

    /** Open the HP editor for a token near the cursor (GM only). */
    openHealthEditor(id, e) {
      const byId = new Map();
      for (const t of (this.scene2d?.tokens?.values() || [])) byId.set(t.data.id, t.data);
      for (const t of (this.scene3d?.tokens?.values() || [])) if (!byId.has(t.data.id)) byId.set(t.data.id, t.data);
      const token = byId.get(id);
      if (!token) return;
      this.healthToken = token;
      this.healthX = e.clientX;
      this.healthY = e.clientY;
    },

    /** Apply an HP edit locally + to the room's engines, then broadcast. */
    onHealthChange({ id, hp }) {
      this.scene2d?.updateHp?.(id, hp);
      this.scene3d?.updateHp?.(id, hp);
      this.sync?.send({ type: 'token:hp', payload: { id, hp } });
      // Keep the editor's token in sync so quick +/- buttons reflect.
      if (this.healthToken) this.healthToken.hp = hp;
    },

    // --- Rich text on canvas ---

    openTextEditor(e) {
      // Place the editor at the click, in screen coords.
      this.textEditor = { x: e.clientX, y: e.clientY };
      this._textWorld = this.adapters[this.mode].worldPointFromEvent(
        this.mode === '2d' ? e : this.ndc(e));
    },

    onTextCommit({ html, text }) {
      const id = 'text_' + Date.now();
      const w = this._textWorld || { x: 0, y: 0 };
      // Store the note in the shared draw space (2D px, 70px per square,
      // centre-anchored in 3D) so saves and remote clients agree.
      const p = this.mode === '3d'
        ? { x: w.x * 70 + 2000, y: (w.z ?? 0) * 70 + 2000 }
        : { x: w.x, y: w.y };
      const rt = { id, ...p, html, text, color: this.drawColor };
      this._pushRichText(rt);
      this.projectRichTexts();
      this.sync?.send({ type: 'draw:text', payload: rt });
      this.textEditor = null;
    },

    /** Project rich text overlay anchors to screen each frame. */
    projectRichTexts() {
      if (this.mode === '2d') {
        const stage = this.scene2d.stage;
        const tr = stage.getAbsoluteTransform();
        const rect = stage.container().getBoundingClientRect();
        for (const rt of this.richTexts) {
          const p = tr.point({ x: rt.x, y: rt.y });
          rt.screenX = rect.left + p.x;
          rt.screenY = rect.top + p.y;
        }
        return;
      }
      if (this.mode === '3d' && this.scene3d) {
        // 3D: anchor the note on the ground where it was drawn (world unit
        // = (px − 2000) / 70) and project it through the camera.
        const camera = this.scene3d.camera;
        const canvas = this.scene3d.renderer?.domElement;
        if (!camera || !canvas) return;
        const v = new this.THREE.Vector3();
        const rect = canvas.getBoundingClientRect();
        for (const rt of this.richTexts) {
          v.set((rt.x - 2000) / 70, 0.9, (rt.y - 2000) / 70).project(camera);
          rt.screenX = rect.left + (v.x * 0.5 + 0.5) * rect.width;
          rt.screenY = rect.top + (-v.y * 0.5 + 0.5) * rect.height;
        }
      }
    },
  },
};
</script>

<style scoped>
.room { position: absolute; inset: 0; display: flex; flex-direction: column; }

.topbar {
  display: flex; align-items: center; gap: 12px; padding: 8px 16px;
  border-bottom: 1px solid var(--g-border, #2d3748);
  background: var(--g-bg-dark, #0f1318);
  flex-shrink: 0;
}
.scene-title { color: var(--g-primary, #0082c9); font-weight: 600; font-size: 14px; }
.spacer { flex: 1; }

.seg {
  display: flex; border: 1px solid var(--g-border, #2d3748); border-radius: 6px; overflow: hidden;
}
.seg button {
  background: transparent; color: var(--g-text-dim, #8b949e); border: 0;
  padding: 5px 14px; cursor: pointer; font: inherit; font-size: 13px;
}
.seg button.on { background: var(--g-primary, #0082c9); color: #fff; font-weight: 700; }

.topbar-btn {
  font: inherit; font-size: 13px; color: var(--g-text, #d8dde4);
  background: var(--g-bg-card, #1e2430); border: 1px solid var(--g-border, #2d3748);
  border-radius: var(--g-radius, 8px); padding: 5px 12px; cursor: pointer;
}
.topbar-btn:hover { border-color: var(--g-primary, #0082c9); }
.topbar-btn.save { background: var(--g-primary, #0082c9); color: #fff; border-color: var(--g-primary, #0082c9); }
.topbar-btn.save:disabled { opacity: .6; cursor: default; }
.party-pill { font-size: 12px; color: var(--g-text-dim, #8b949e); padding: 4px 10px;
  border: 1px solid var(--g-border, #2d3748); border-radius: 20px; margin-right: 8px; }
.topbar-btn.back { color: var(--g-text-dim, #8b949e); }

.surface { position: relative; flex: 1; overflow: hidden; }
.stage2d, .canvas3d { position: absolute; inset: 0; width: 100%; height: 100%; }

/* Left toolbar */
.tools {
  position: absolute; left: 12px; top: 50%; transform: translateY(-50%);
  display: flex; flex-direction: column; gap: 4px; padding: 8px;
  border-radius: 12px;
  background: var(--g-bg-dark, #0f1318);
  border: 1px solid var(--g-border, #2d3748);
}
.tool {
  width: 40px; height: 40px; border-radius: 8px;
  border: 1px solid transparent;
  background: transparent; color: var(--g-text-dim, #8b949e);
  cursor: pointer; font-size: 17px; display: flex; align-items: center; justify-content: center;
}
.tool:hover { background: var(--g-bg-card, #1e2430); color: var(--g-text, #d8dde4); }
.tool.on { border-color: var(--g-primary, #0082c9); color: var(--g-primary, #0082c9);
  background: color-mix(in srgb, var(--g-primary, #0082c9) 12%, transparent); }
.tool-divider { height: 1px; background: var(--g-border, #2d3748); margin: 2px 0; }

/* Bottom hint bar */
.hint-bar {
  position: absolute; bottom: 0; left: 0; right: 0; padding: 5px 14px;
  background: var(--g-bg-dark, #0f1318); border-top: 1px solid var(--g-border, #2d3748);
  font-size: 11px; color: var(--g-text-dim, #8b949e); text-align: center;
  pointer-events: none;
}

/* Contextual tool options (measure units, AoE shape, fog controls…).
   Centred inside the free area between the tool rail and the dice panel —
   centring across the whole surface pushed the wide bars (fog has the most
   controls) underneath the dice panel, which is a sibling with a higher
   z-index, so its right-hand buttons could not be clicked at all. Wrapping
   keeps every control reachable when the free area is narrow. */
.tool-options {
  position: absolute; bottom: 32px;
  left: 76px; right: 366px; transform: none;
  display: flex; align-items: center; justify-content: center;
  flex-wrap: wrap; row-gap: 6px;
  gap: 6px; padding: 6px 10px;
  background: var(--g-bg-dark, #0f1318); border: 1px solid var(--g-border, #2d3748);
  border-radius: 10px; z-index: 5;
}
/* Collapsed dice panel only occupies its toggle, so give the bar its space. */
.surface:has(.dice-panel.collapsed) .tool-options { right: 76px; }
.tool-options .opt-label { font-size: 11px; color: var(--g-text-dim, #8b949e);
  text-transform: uppercase; letter-spacing: .08em; margin-right: 2px; }
.tool-options button {
  background: var(--g-bg-card, #1e2430); color: var(--g-text-dim, #8b949e);
  border: 1px solid var(--g-border, #2d3748); border-radius: 6px;
  padding: 4px 10px; font: inherit; font-size: 12px; cursor: pointer; text-transform: capitalize;
}
.tool-options button:hover { color: var(--g-text, #d8dde4); border-color: var(--g-primary, #0082c9); }
.tool-options button.on { background: var(--g-primary, #0082c9); color: #fff; border-color: var(--g-primary, #0082c9); font-weight: 600; }
.tool-options button.danger { color: #e74c3c; }
.tool-options button.danger:hover { color: #fff; background: #e74c3c; border-color: #e74c3c; }
.tool-options .opt-sep { width: 1px; height: 18px; background: var(--g-border, #2d3748); margin: 0 2px; }
.tool-options .opt-hint { font-size: 10px; color: var(--g-text-dim, #8b949e); font-style: italic; }
.tool-options button:disabled { opacity: .35; cursor: default; }
/* Selection bar sits a row above the tool-options bar so both can coexist. */
.token-options { bottom: 76px; }
.token-options .opt-label { max-width: 160px; overflow: hidden; text-overflow: ellipsis;
  white-space: nowrap; text-transform: none; letter-spacing: 0; font-size: 12px;
  color: var(--g-text, #d8dde4); }
.build-color { width: 28px; height: 22px; border: none; background: none; vertical-align: middle; cursor: pointer; padding: 0; }
.build-range { width: 70px; vertical-align: middle; margin: 0 4px; }
.fog-check { margin-left: 4px; vertical-align: middle; cursor: pointer; }
.build-palette { flex-wrap: wrap; max-width: 92vw; }

/* Transient toast */
.measure-label {
  position: fixed; transform: translate(-50%, -140%);
  background: rgba(20,24,31,.92); color: #ffe9a8; font-weight: 700;
  font-size: 14px; padding: 4px 10px; border-radius: 8px;
  border: 1px solid #e0c068; pointer-events: none; z-index: 30; white-space: nowrap;
}
.toast {
  position: absolute; top: 16px; left: 50%; transform: translateX(-50%);
  background: var(--g-error); border: 1px solid var(--g-error); color: #fff;
  padding: 10px 16px; border-radius: var(--g-radius); font-size: 13px; z-index: 20;
  max-width: 80%; box-shadow: var(--g-shadow);
}
.rich-text-layer { position: absolute; inset: 0; pointer-events: none; z-index: 15; }
.rich-text-item {
  position: fixed; transform: translate(0, -50%);
  font-family: "Iowan Old Style","Palatino Linotype",Georgia,serif;
  font-size: 18px; line-height: 1.35; text-shadow: 0 1px 3px rgba(0,0,0,.8);
  white-space: pre-wrap; max-width: 340px;
}
.rich-text-item :deep(h1) { font-size: 1.4em; margin: 2px 0; }
.rich-text-item :deep(h2) { font-size: 1.15em; margin: 2px 0; }
.rich-text-item :deep(ul), .rich-text-item :deep(ol) { margin: 2px 0 2px 18px; }
</style>
