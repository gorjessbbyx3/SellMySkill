<script setup>
import { ref, onMounted, computed } from 'vue'
import { useRouter } from 'vue-router'
import AgentOffice3D from '../components/AgentOffice3D.vue'

const router = useRouter()
const missions = ref([])
const stats = ref({ total: 0, executing: 0, completed: 0, planning: 0 })
const loading = ref(true)
const activeTab = ref('team')

const recentMissions = computed(() => missions.value.slice(0, 4))
const activeMissions = computed(() => missions.value.filter(m => m.status === 'executing'))
const activeMissionId = computed(() => activeMissions.value[0]?.id || null)

const particles = Array.from({ length: 40 }, (_, i) => ({
  id: i,
  left: `${Math.random() * 100}%`,
  top: `${Math.random() * 100}%`,
  size: `${Math.random() * 3 + 2}px`,
  color: ['#f0883e', '#ffa657', '#ff6b35', '#e06030'][Math.floor(Math.random() * 4)],
  duration: `${Math.random() * 30 + 40}s`,
  delay: `-${Math.random() * 60}s`,
  opacity: Math.random() * 0.2 + 0.05
}))

onMounted(async () => {
  try {
    const res = await fetch('/api/missions')
    if (res.ok) {
      const data = await res.json()
      missions.value = data.missions || []
      stats.value.total = missions.value.length
      stats.value.executing = missions.value.filter(m => m.status === 'executing').length
      stats.value.completed = missions.value.filter(m => m.status === 'completed').length
      stats.value.planning = missions.value.filter(m => ['gathering_info', 'planning', 'awaiting_approval'].includes(m.status)).length
      if (stats.value.executing > 0) {
        liveAgents.value = liveAgents.value.map((a, i) => ({
          ...a, status: i < 4 ? 'active' : 'idle',
          currentTask: i < 4 ? 'Building your business kit' : null,
        }))
      }
    }
  } catch { /* ignore */ }
  loading.value = false
})

function statusLabel(s) {
  return {
    gathering_info: 'Researching', planning: 'Planning', awaiting_approval: 'Review Ready',
    executing: 'Building', completed: 'Kit Complete'
  }[s] || s
}

function timeAgo(d) {
  if (!d) return ''
  const diff = Math.floor((Date.now() - new Date(d)) / 1000)
  if (diff < 60) return 'just now'
  if (diff < 3600) return `${Math.floor(diff / 60)}m ago`
  if (diff < 86400) return `${Math.floor(diff / 3600)}h ago`
  return `${Math.floor(diff / 86400)}d ago`
}

const agents = [
  { id: 'alex', avatar: 'A', name: 'Alex', role: 'Team Leader', color: '#58a6ff',
    description: 'Coordinates the team, breaks down goals into phases, and ensures everyone is aligned on your business kit.', capabilities: ['Planning', 'Delegation', 'Strategy'], tasksCompleted: 0, collaborations: 0, workflowsCreated: 0 },
  { id: 'maya', avatar: 'M', name: 'Maya', role: 'Market Research', color: '#f0883e',
    description: 'Deep-dives into your market, competitors, and pricing trends to inform your landing page and positioning.', capabilities: ['Research', 'Analysis', 'Reports'], tasksCompleted: 0, collaborations: 0, workflowsCreated: 0 },
  { id: 'jordan', avatar: 'J', name: 'Jordan', role: 'Product Strategy', color: '#a371f7',
    description: 'Translates research into your 3-tier pricing model, pitch deck, and product positioning strategy.', capabilities: ['Pricing', 'Pitch Decks', 'Roadmaps'], tasksCompleted: 0, collaborations: 0, workflowsCreated: 0 },
  { id: 'sam', avatar: 'S', name: 'Sam', role: 'Core Builder', color: '#3fb950',
    description: 'Builds your sales tracking system, storefront setup guide, and technical business infrastructure.', capabilities: ['Systems', 'Automation', 'Tools'], tasksCompleted: 0, collaborations: 0, workflowsCreated: 0 },
  { id: 'riley', avatar: 'R', name: 'Riley', role: 'Launch Ops', color: '#79c0ff',
    description: 'Handles your business setup checklist, EIN filing steps, platform recommendations and go-live prep.', capabilities: ['Setup', 'Checklists', 'Launch'], tasksCompleted: 0, collaborations: 0, workflowsCreated: 0 },
  { id: 'casey', avatar: 'C', name: 'Casey', role: 'Quality & Compliance', color: '#d2a8ff',
    description: 'Reviews every deliverable, checks legal basics, and ensures your business is set up right from day one.', capabilities: ['Review', 'Legal Basics', 'QA'], tasksCompleted: 0, collaborations: 0, workflowsCreated: 0 },
  { id: 'taylor', avatar: 'T', name: 'Taylor', role: 'Growth & Marketing', color: '#f778ba',
    description: 'Writes your landing page copy, 30-day social calendar, and email outreach templates to attract clients.', capabilities: ['Copywriting', 'Social', 'Email'], tasksCompleted: 0, collaborations: 0, workflowsCreated: 0 },
  { id: 'morgan', avatar: 'O', name: 'Morgan', role: 'Business Ops', color: '#ffa657',
    description: 'Manages financial setup, bookkeeping basics, and operational processes to keep your business running smoothly.', capabilities: ['Finance', 'Operations', 'Scaling'], tasksCompleted: 0, collaborations: 0, workflowsCreated: 0 },
]

const liveAgents = ref(agents.map(a => ({ ...a, status: 'idle', currentTask: null })))
</script>

<template>
  <div class="home-view">
    <div class="particles-bg">
      <div v-for="p in particles" :key="p.id" class="particle"
        :style="{ left: p.left, top: p.top, width: p.size, height: p.size, backgroundColor: p.color, animationDuration: p.duration, animationDelay: p.delay, opacity: p.opacity }">
      </div>
      <div class="glow glow-1"></div>
      <div class="glow glow-2"></div>
    </div>

    <div class="home-content">

      <!-- ── Hero ─────────────────────────────────────────────────────── -->
      <section class="hero-section">
        <div class="hero-badge">
          <span class="badge-dot"></span>
          8 AI agents · Full business kit in one run
        </div>
        <h1 class="hero-title">
          Turn Your Skill Into<br>
          <span class="gradient-text">a Business</span>
        </h1>
        <p class="hero-subtitle">
          Describe what you can do. Your AI team builds the complete business kit —
          landing page, pricing, social calendar, pitch deck, and everything else you need to launch.
        </p>
        <div class="hero-actions">
          <button class="btn-primary" @click="router.push('/missions')">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/></svg>
            Launch My Hustle
          </button>
          <button class="btn-secondary" @click="router.push('/activity')">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/></svg>
            View Activity
          </button>
        </div>

        <!-- Kit preview pills -->
        <div class="kit-pills">
          <span class="kit-pill">🌐 Landing Page</span>
          <span class="kit-pill">💰 Pricing Tiers</span>
          <span class="kit-pill">📅 Social Calendar</span>
          <span class="kit-pill">📊 Pitch Deck</span>
          <span class="kit-pill">🛒 Storefront Guide</span>
          <span class="kit-pill">📧 Email Templates</span>
          <span class="kit-pill">✅ Setup Checklist</span>
          <span class="kit-pill">📈 Sales Tracking</span>
        </div>
      </section>

      <!-- ── Stats ─────────────────────────────────────────────────────── -->
      <section class="stats-row" v-if="stats.total > 0">
        <div class="stat-card" @click="router.push('/missions')">
          <div class="stat-number">{{ stats.total }}</div>
          <div class="stat-label">Hustles Launched</div>
        </div>
        <div class="stat-card building" @click="router.push('/activity')">
          <div class="stat-number">{{ stats.executing }}</div>
          <div class="stat-label">Building Now</div>
          <div class="stat-pulse" v-if="stats.executing > 0"></div>
        </div>
        <div class="stat-card complete" @click="router.push('/missions')">
          <div class="stat-number">{{ stats.completed }}</div>
          <div class="stat-label">Kits Complete</div>
        </div>
      </section>

      <!-- ── Active hustles ─────────────────────────────────────────────── -->
      <section v-if="activeMissions.length > 0" class="active-section">
        <div class="section-header">
          <h2 class="section-title">
            <span class="live-dot"></span>
            Agents Working Now
          </h2>
          <button class="see-all-btn" @click="router.push('/activity')">View activity</button>
        </div>
        <div class="active-grid">
          <div v-for="m in activeMissions" :key="m.id" class="active-card glass-card" @click="router.push(`/missions/${m.id}`)">
            <div class="active-card-top">
              <div class="card-status-badge building">
                <span class="dot"></span>Building kit
              </div>
              <span class="card-time">{{ timeAgo(m.updated_at || m.created_at) }}</span>
            </div>
            <h3 class="card-goal">{{ m.goal?.substring(0, 120) }}{{ m.goal?.length > 120 ? '…' : '' }}</h3>
            <div class="active-progress">
              <div class="progress-bar"><div class="progress-fill"></div></div>
            </div>
            <div class="active-footer">
              <div class="active-agents-row">
                <div v-for="(a, i) in agents.slice(0, 5)" :key="i" class="mini-avatar" :style="{ background: a.color, zIndex: 8-i }">{{ a.avatar }}</div>
                <span class="agents-working">8 agents building</span>
              </div>
              <button class="view-kit-btn" @click.stop="router.push(`/missions/${m.id}/kit`)">View Kit →</button>
            </div>
          </div>
        </div>
      </section>

      <!-- ── Recent hustles ─────────────────────────────────────────────── -->
      <section class="recent-section" v-if="recentMissions.length > 0">
        <div class="section-header">
          <h2 class="section-title">Your Hustles</h2>
          <button class="see-all-btn" @click="router.push('/missions')">See all</button>
        </div>
        <div class="missions-grid">
          <div v-for="m in recentMissions" :key="m.id" class="mission-card glass-card" @click="router.push(`/missions/${m.id}`)">
            <div class="card-status-badge" :class="m.status">
              <span class="dot"></span>{{ statusLabel(m.status) }}
            </div>
            <h3 class="card-goal">{{ m.goal?.substring(0, 100) }}{{ m.goal?.length > 100 ? '…' : '' }}</h3>
            <div class="card-footer">
              <span class="card-time">{{ timeAgo(m.updated_at || m.created_at) }}</span>
              <button class="view-kit-btn-sm" @click.stop="router.push(`/missions/${m.id}/kit`)">
                <svg width="11" height="11" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/></svg>
                View Kit
              </button>
            </div>
          </div>
        </div>
      </section>

      <!-- ── Empty state ─────────────────────────────────────────────────── -->
      <section v-if="!loading && missions.length === 0" class="empty-state">
        <div class="empty-icon">🚀</div>
        <h2>Ready when you are</h2>
        <p>Describe your skill and your AI team will build a complete business kit for you.</p>
        <button class="btn-primary" @click="router.push('/missions')">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/></svg>
          Launch My Hustle
        </button>
      </section>

      <!-- ── Tabs: Team + Headquarters ──────────────────────────────────── -->
      <section class="tabs-section">
        <div class="tabs-header">
          <button class="tab-btn" :class="{ active: activeTab === 'team' }" @click="activeTab = 'team'">
            <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>
            Your Team
          </button>
          <button class="tab-btn" :class="{ active: activeTab === 'hq' }" @click="activeTab = 'hq'">
            <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="18" height="18" rx="2"/><path d="M3 9h18M9 21V9"/></svg>
            Headquarters
          </button>
        </div>

        <!-- Team Tab -->
        <div v-if="activeTab === 'team'" class="tab-content">
          <div class="team-tab-header">
            <h2 class="team-tab-title">Your AI Team</h2>
            <p class="team-tab-sub">8 specialists that collaborate to build your complete business kit</p>
          </div>

          <div class="agents-grid">
            <div
              v-for="agent in liveAgents"
              :key="agent.id"
              class="agent-card glass-card"
              :class="{ active: agent.status === 'active' }"
            >
              <div class="card-header-row">
                <div class="agent-avatar-lg" :style="{ background: agent.color }">{{ agent.avatar }}</div>
                <div class="agent-status-indicator" :class="agent.status">
                  <span class="status-pip"></span>
                  {{ agent.status === 'active' ? 'Working' : 'Ready' }}
                </div>
              </div>
              <h3 class="agent-name">{{ agent.name }}</h3>
              <div class="agent-role">{{ agent.role }}</div>
              <p class="agent-desc">{{ agent.description }}</p>
              <div class="agent-capabilities">
                <span v-for="cap in agent.capabilities" :key="cap" class="cap-tag">{{ cap }}</span>
              </div>
              <div class="agent-stats-row">
                <div class="agent-stat">
                  <div class="agent-stat-num">{{ agent.tasksCompleted }}</div>
                  <div class="agent-stat-label">Tasks</div>
                </div>
                <div class="agent-stat">
                  <div class="agent-stat-num">{{ agent.collaborations }}</div>
                  <div class="agent-stat-label">Collabs</div>
                </div>
                <div class="agent-stat">
                  <div class="agent-stat-num">{{ agent.workflowsCreated }}</div>
                  <div class="agent-stat-label">Workflows</div>
                </div>
              </div>
              <div v-if="agent.currentTask" class="agent-current-task">
                <div class="current-label">Currently</div>
                <div class="current-task">{{ agent.currentTask }}</div>
              </div>
            </div>
          </div>

          <div class="collab-section">
            <h2 class="section-title">How They Work Together</h2>
            <p class="section-subtitle">Your agents autonomously coordinate, share research, and deliver each piece of your kit.</p>
            <div class="collab-grid">
              <div class="collab-card glass-card">
                <div class="collab-icon" style="background: rgba(240,136,62,0.12); color: #f0883e;">
                  <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/></svg>
                </div>
                <h3>Self-Organizing</h3>
                <p>Agents elect a leader, plan phases, and assign deliverables among themselves — no manual setup required.</p>
              </div>
              <div class="collab-card glass-card">
                <div class="collab-icon" style="background: rgba(163,113,247,0.12); color: #a371f7;">
                  <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/></svg>
                </div>
                <h3>Real-Time Collaboration</h3>
                <p>Agents share findings, review each other's work, and coordinate tasks. Watch it all in the activity feed.</p>
              </div>
              <div class="collab-card glass-card">
                <div class="collab-icon" style="background: rgba(63,185,80,0.12); color: #3fb950;">
                  <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
                </div>
                <h3>Complete Kit Delivery</h3>
                <p>Every deliverable is tracked and surfaced in one place. You get a full business kit — ready to use.</p>
              </div>
            </div>
          </div>

          <div class="video-section">
            <h2 class="section-title">See It In Action</h2>
            <p class="section-subtitle">Watch how your AI team builds a complete business kit from a single description.</p>
            <div class="video-embed-wrapper">
              <iframe
                src="https://www.youtube.com/embed/Kcb1W5o0mLM?rel=0&modestbranding=1&color=white"
                title="SellMySkill Product Overview"
                frameborder="0"
                allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
                allowfullscreen
              ></iframe>
            </div>
          </div>
        </div>

        <!-- Headquarters Tab -->
        <div v-if="activeTab === 'hq'" class="tab-content hq-tab">
          <div class="hq-header">
            <div>
              <h2 class="team-tab-title">Team Headquarters</h2>
              <p class="team-tab-sub">Watch your AI agents move around, collaborate, and build your kit in real time</p>
            </div>
            <button v-if="activeMissionId" class="see-all-btn" @click="router.push(`/missions/${activeMissionId}/office3d`)">
              Full screen →
            </button>
          </div>
          <AgentOffice3D :missionId="activeMissionId" embedHeight="580px" />
        </div>
      </section>

    </div>
  </div>
</template>

<style scoped>
.home-view {
  width: 100%;
  min-height: calc(100vh - var(--topbar-h, 56px));
  background: #0a0e17;
  position: relative;
  overflow-x: hidden;
  overflow-y: auto;
  font-family: 'Inter', sans-serif;
}

.particles-bg {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 0;
}

.glow {
  position: absolute;
  border-radius: 50%;
  filter: blur(120px);
}
.glow-1 {
  width: 600px; height: 400px;
  background: rgba(240,136,62,0.06);
  top: -100px; right: 10%;
  animation: glowDrift 20s ease-in-out infinite;
}
.glow-2 {
  width: 500px; height: 400px;
  background: rgba(163,113,247,0.04);
  bottom: 20%; left: -100px;
  animation: glowDrift 25s ease-in-out infinite reverse;
}
@keyframes glowDrift { 0%, 100% { transform: translate(0, 0); } 50% { transform: translate(30px, 20px); } }

.particle {
  position: absolute;
  border-radius: 50%;
  animation: float 30s linear infinite;
}
@keyframes float {
  0% { transform: translate(0, 0) scale(1); }
  25% { transform: translate(10px, -20px) scale(1.2); }
  50% { transform: translate(-15px, 10px) scale(0.8); }
  75% { transform: translate(20px, 15px) scale(1.1); }
  100% { transform: translate(0, 0) scale(1); }
}

.home-content {
  position: relative;
  z-index: 1;
  max-width: 1100px;
  margin: 0 auto;
  padding: 0 24px 80px;
}

/* ── Hero ─────────────────────────────────────────────────────────────── */
.hero-section {
  text-align: center;
  padding: 72px 0 48px;
}

.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 6px 16px;
  background: rgba(240,136,62,0.1);
  border: 1px solid rgba(240,136,62,0.2);
  border-radius: 20px;
  color: #f0883e;
  font-size: 13px;
  font-weight: 600;
  margin-bottom: 24px;
  letter-spacing: 0.2px;
}

.badge-dot {
  width: 6px; height: 6px;
  border-radius: 50%;
  background: #f0883e;
  animation: pulse 2s ease-in-out infinite;
}

.hero-title {
  font-size: 62px;
  font-weight: 800;
  margin: 0 0 20px;
  letter-spacing: -2px;
  line-height: 1.1;
  color: #e6edf3;
}

.gradient-text {
  background: linear-gradient(135deg, #f0883e, #ffa657, #ff6b35);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.hero-subtitle {
  font-size: 19px;
  color: #8b949e;
  max-width: 620px;
  margin: 0 auto 32px;
  line-height: 1.6;
}

.hero-actions {
  display: flex;
  gap: 12px;
  justify-content: center;
  margin-bottom: 32px;
}

.btn-primary {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 14px 28px;
  background: linear-gradient(135deg, #e06030 0%, #f0883e 50%, #ffa657 100%);
  color: #fff;
  border: none;
  border-radius: 12px;
  font-size: 16px;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.3s;
  box-shadow: 0 4px 24px rgba(240,136,62,0.3);
}
.btn-primary:hover { transform: translateY(-2px); box-shadow: 0 8px 32px rgba(240,136,62,0.4); }

.btn-secondary {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 14px 28px;
  background: rgba(255,255,255,0.05);
  border: 1px solid #30363d;
  color: #c9d1d9;
  border-radius: 12px;
  font-size: 16px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s;
}
.btn-secondary:hover { background: rgba(255,255,255,0.1); border-color: #484f58; }

.kit-pills {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  justify-content: center;
  margin-top: 8px;
}

.kit-pill {
  padding: 5px 12px;
  background: rgba(255,255,255,0.03);
  border: 1px solid rgba(255,255,255,0.07);
  border-radius: 20px;
  font-size: 12px;
  color: #8b949e;
}

/* ── Stats ─────────────────────────────────────────────────────────────── */
.stats-row {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 14px;
  margin-bottom: 48px;
}

.stat-card {
  background: rgba(255,255,255,0.03);
  border: 1px solid rgba(255,255,255,0.06);
  border-radius: 16px;
  padding: 22px;
  text-align: center;
  backdrop-filter: blur(10px);
  position: relative;
  overflow: hidden;
  transition: all 0.3s;
  cursor: pointer;
}
.stat-card:hover { border-color: rgba(255,255,255,0.12); transform: translateY(-2px); }
.stat-card.building { border-color: rgba(240,136,62,0.25); }
.stat-card.complete { border-color: rgba(63,185,80,0.2); }

.stat-pulse {
  position: absolute; top: 8px; right: 8px;
  width: 8px; height: 8px; border-radius: 50%;
  background: #f0883e;
  animation: pulse 2s ease-in-out infinite;
}

.stat-number { font-size: 34px; font-weight: 700; color: #e6edf3; line-height: 1; margin-bottom: 6px; }
.stat-label { font-size: 12px; color: #8b949e; font-weight: 500; }

/* ── Active missions ───────────────────────────────────────────────────── */
.active-section { margin-bottom: 48px; }

.live-dot {
  display: inline-block;
  width: 8px; height: 8px; border-radius: 50%;
  background: #f0883e;
  margin-right: 8px;
  animation: pulse 1.5s ease-in-out infinite;
  vertical-align: middle;
}

.active-grid { display: grid; grid-template-columns: 1fr; gap: 16px; }
.active-card { padding: 24px; cursor: pointer; }
.active-card-top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px; }
.active-progress { margin-bottom: 14px; }
.progress-bar { width: 100%; height: 4px; background: rgba(255,255,255,0.06); border-radius: 2px; overflow: hidden; }
.progress-fill {
  height: 100%;
  width: 60%;
  background: linear-gradient(90deg, #f0883e, #ffa657);
  border-radius: 2px;
  animation: progressPulse 2s ease-in-out infinite;
}
@keyframes progressPulse { 0%, 100% { opacity: 0.7; } 50% { opacity: 1; } }

.active-footer { display: flex; justify-content: space-between; align-items: center; }
.active-agents-row { display: flex; align-items: center; gap: 8px; }
.mini-avatar {
  width: 24px; height: 24px; border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  font-weight: 700; font-size: 10px; color: #fff;
  border: 2px solid #0a0e17;
  margin-right: -6px;
}
.agents-working { font-size: 12px; color: #8b949e; margin-left: 14px; }
.view-kit-btn {
  background: none; border: 1px solid rgba(240,136,62,0.3);
  color: #f0883e; font-size: 12px; cursor: pointer;
  padding: 5px 12px; border-radius: 8px;
  transition: all 0.2s;
}
.view-kit-btn:hover { background: rgba(240,136,62,0.1); }

.view-kit-btn-sm {
  display: flex; align-items: center; gap: 4px;
  background: rgba(240, 136, 62, 0.12);
  border: 1px solid rgba(240, 136, 62, 0.25);
  color: #f0883e;
  font-size: 11px; font-weight: 600;
  padding: 4px 10px; border-radius: 6px;
  cursor: pointer; transition: all 0.2s;
  white-space: nowrap;
}
.view-kit-btn-sm:hover { background: rgba(240, 136, 62, 0.2); }

/* ── Recent section ────────────────────────────────────────────────────── */
.recent-section { margin-bottom: 56px; }

.section-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 18px; }
.section-title { font-size: 20px; font-weight: 700; color: #e6edf3; margin: 0; }
.see-all-btn { background: none; border: none; color: #f0883e; font-size: 14px; cursor: pointer; padding: 4px 8px; transition: color 0.2s; }
.see-all-btn:hover { color: #ffa657; }

.glass-card {
  background: rgba(255,255,255,0.03);
  border: 1px solid rgba(255,255,255,0.06);
  border-radius: 16px;
  backdrop-filter: blur(10px);
  transition: all 0.3s;
}
.glass-card:hover { background: rgba(255,255,255,0.05); border-color: rgba(255,255,255,0.1); transform: translateY(-2px); box-shadow: 0 8px 32px rgba(0,0,0,0.3); }

.missions-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 14px; }
.mission-card { padding: 20px 24px; cursor: pointer; }

.card-status-badge {
  display: inline-flex; align-items: center; gap: 5px;
  font-size: 11px; font-weight: 600; text-transform: uppercase;
  letter-spacing: 0.5px; margin-bottom: 10px;
  padding: 3px 10px; border-radius: 10px;
}
.dot { width: 6px; height: 6px; border-radius: 50%; }

.card-status-badge.gathering_info { color: #58a6ff; background: rgba(88,166,255,0.1); }
.card-status-badge.gathering_info .dot { background: #58a6ff; }
.card-status-badge.planning { color: #a371f7; background: rgba(163,113,247,0.1); }
.card-status-badge.planning .dot { background: #a371f7; }
.card-status-badge.awaiting_approval { color: #d29922; background: rgba(210,153,34,0.1); }
.card-status-badge.awaiting_approval .dot { background: #d29922; }
.card-status-badge.executing,
.card-status-badge.building { color: #f0883e; background: rgba(240,136,62,0.1); }
.card-status-badge.executing .dot,
.card-status-badge.building .dot { background: #f0883e; animation: pulse 1.5s infinite; }
.card-status-badge.completed { color: #3fb950; background: rgba(63,185,80,0.1); }
.card-status-badge.completed .dot { background: #3fb950; }

.card-goal { font-size: 14px; font-weight: 600; color: #e6edf3; margin: 0 0 12px; line-height: 1.4; }
.card-footer { display: flex; justify-content: space-between; align-items: center; }
.card-time { font-size: 12px; color: #484f58; }

/* ── Empty state ────────────────────────────────────────────────────────── */
.empty-state {
  text-align: center;
  padding: 64px 0;
  margin-bottom: 40px;
}
.empty-icon { font-size: 48px; margin-bottom: 20px; }
.empty-state h2 { font-size: 24px; font-weight: 700; color: #e6edf3; margin: 0 0 10px; }
.empty-state p { font-size: 16px; color: #8b949e; margin: 0 0 28px; }

/* ── Tabs ────────────────────────────────────────────────────────────────── */
.tabs-section { margin-top: 16px; }

.tabs-header {
  display: flex;
  gap: 4px;
  margin-bottom: 0;
  border-bottom: 1px solid rgba(255,255,255,0.06);
  padding-bottom: 0;
}

.tab-btn {
  display: flex;
  align-items: center;
  gap: 7px;
  padding: 12px 20px;
  background: none;
  border: none;
  border-bottom: 2px solid transparent;
  color: #8b949e;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s;
  margin-bottom: -1px;
  font-family: 'Inter', sans-serif;
}
.tab-btn:hover { color: #c9d1d9; }
.tab-btn.active { color: #f0883e; border-bottom-color: #f0883e; }

.tab-content {
  padding-top: 36px;
}

/* ── Team tab ────────────────────────────────────────────────────────────── */
.team-tab-header { margin-bottom: 28px; }
.team-tab-title { font-size: 24px; font-weight: 800; color: #e6edf3; margin: 0 0 6px; }
.team-tab-sub { font-size: 15px; color: #8b949e; margin: 0; }

.agents-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 14px;
  margin-bottom: 52px;
}

.agent-card { padding: 22px; }
.agent-card.active { border-color: rgba(240,136,62,0.2); }

.card-header-row { display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px; }

.agent-avatar-lg {
  width: 42px; height: 42px; border-radius: 12px;
  display: flex; align-items: center; justify-content: center;
  font-weight: 700; font-size: 17px; color: #fff;
}

.agent-status-indicator {
  display: flex; align-items: center; gap: 5px;
  font-size: 11px; font-weight: 600; text-transform: uppercase;
  letter-spacing: 0.5px; padding: 3px 10px; border-radius: 10px;
}
.agent-status-indicator.active { color: #f0883e; background: rgba(240,136,62,0.1); }
.agent-status-indicator.active .status-pip { background: #f0883e; animation: pulse 1.5s ease-in-out infinite; }
.agent-status-indicator.idle { color: #8b949e; background: rgba(139,148,158,0.1); }
.agent-status-indicator.idle .status-pip { background: #484f58; }
.status-pip { width: 6px; height: 6px; border-radius: 50%; }

.agent-name { font-size: 17px; font-weight: 700; color: #e6edf3; margin: 0 0 2px; }
.agent-role { font-size: 12px; color: #8b949e; margin-bottom: 9px; }
.agent-desc { font-size: 13px; color: #8b949e; line-height: 1.5; margin: 0 0 12px; }
.agent-capabilities { display: flex; flex-wrap: wrap; gap: 5px; margin-bottom: 12px; }
.cap-tag { padding: 3px 9px; background: rgba(255,255,255,0.04); border: 1px solid rgba(255,255,255,0.06); border-radius: 8px; font-size: 11px; color: #8b949e; }

.agent-stats-row { display: flex; gap: 0; border: 1px solid #21262d; border-radius: 10px; overflow: hidden; margin-bottom: 10px; }
.agent-stat { flex: 1; text-align: center; padding: 8px 4px; border-right: 1px solid #21262d; }
.agent-stat:last-child { border-right: none; }
.agent-stat-num { font-size: 16px; font-weight: 700; color: #e6edf3; line-height: 1.2; }
.agent-stat-label { font-size: 10px; color: #484f58; text-transform: uppercase; letter-spacing: 0.4px; margin-top: 2px; }

.agent-current-task { padding: 9px 12px; background: rgba(240,136,62,0.06); border: 1px solid rgba(240,136,62,0.15); border-radius: 10px; margin-top: 10px; }
.current-label { font-size: 10px; text-transform: uppercase; letter-spacing: 0.5px; color: #f0883e; font-weight: 600; margin-bottom: 2px; }
.current-task { font-size: 13px; color: #c9d1d9; }

.video-section {
  margin-bottom: 52px;
}
.video-embed-wrapper {
  position: relative;
  width: 100%;
  max-width: 800px;
  margin: 0 auto;
  padding-bottom: 56.25%;
  border-radius: 16px;
  overflow: hidden;
  border: 1px solid rgba(255,255,255,0.08);
  box-shadow: 0 8px 40px rgba(0,0,0,0.4), 0 0 60px rgba(240,136,62,0.06);
  background: #000;
}
.video-embed-wrapper iframe {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  border: none;
}

.collab-section { margin-bottom: 16px; }
.section-subtitle { font-size: 15px; color: #8b949e; margin: 6px 0 22px; max-width: 600px; }
.collab-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; }
.collab-card { padding: 22px; }
.collab-icon { width: 42px; height: 42px; border-radius: 11px; display: flex; align-items: center; justify-content: center; margin-bottom: 12px; }
.collab-card h3 { font-size: 15px; font-weight: 600; color: #e6edf3; margin: 0 0 6px; }
.collab-card p { font-size: 13px; color: #8b949e; margin: 0; line-height: 1.5; }

/* ── HQ tab ──────────────────────────────────────────────────────────────── */
.hq-tab {}
.hq-header { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 20px; }

@keyframes pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.3; } }

@media (max-width: 900px) {
  .hero-title { font-size: 42px; }
  .stats-row { grid-template-columns: repeat(2, 1fr); }
  .missions-grid { grid-template-columns: 1fr; }
  .collab-grid { grid-template-columns: 1fr; }
  .agents-grid { grid-template-columns: 1fr; }
}

@media (max-width: 600px) {
  .home-content { padding: 0 12px 60px; }
  .hero-section { padding: 40px 0 32px; }
  .hero-title { font-size: 30px; letter-spacing: -1px; }
  .hero-subtitle { font-size: 15px; margin-bottom: 24px; }
  .hero-badge { font-size: 11px; padding: 5px 12px; }
  .hero-actions { flex-direction: column; align-items: stretch; }
  .btn-primary, .btn-secondary { justify-content: center; font-size: 14px; padding: 12px 20px; }
  .kit-pills { gap: 6px; }
  .kit-pill { font-size: 10px; padding: 4px 8px; }
  .stats-row { grid-template-columns: repeat(3, 1fr); gap: 8px; }
  .stat-card { padding: 14px 10px; }
  .stat-number { font-size: 24px; }
  .stat-label { font-size: 10px; }
  .section-header { flex-direction: column; gap: 8px; align-items: flex-start; }
  .missions-grid { grid-template-columns: 1fr; }
  .tabs-header { overflow-x: auto; -webkit-overflow-scrolling: touch; }
  .tab-btn { padding: 10px 14px; font-size: 13px; white-space: nowrap; }
  .team-tab-title { font-size: 20px; }
  .team-tab-sub { font-size: 13px; }
  .collab-grid { grid-template-columns: 1fr; }
  .agents-grid { grid-template-columns: 1fr; }
  .hq-header { flex-direction: column; gap: 10px; }
  .active-card { padding: 16px; }
  .active-footer { flex-direction: column; gap: 10px; align-items: flex-start; }
}
</style>
