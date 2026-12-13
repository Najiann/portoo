<template>
  <div class="portfolio-root" :data-theme="currentTheme">
    <a href="#main-content" class="skip-link">Lewati ke konten utama</a>

    <!-- Top Scroll Hairline -->
    <div class="scroll-progress-track" aria-hidden="true">
      <div class="scroll-progress-fill" :style="{ width: scrollProgress + '%' }"></div>
    </div>

    <!-- MINIMALIST HEADER (Reference Style) -->
    <header class="site-header" :class="{ scrolled: scrollY > 18 }">
      <div class="header-inner">
        <div class="header-left">
          <button
            @click="handleMonogramClick"
            class="header-avatar-btn"
            aria-label="Foto profil Jihan Aulia"
            title="Jihan Aulia"
          >
            <img
              v-if="!avatarFailed"
              :src="profileAvatarUrl"
              alt="Foto profil Jihan Aulia"
              class="header-avatar-img"
              @error="avatarFailed = true"
            />
            <span v-else class="header-avatar-fallback">JA</span>
          </button>

          <button
            @click="copyEmail"
            class="header-email-link"
            :title="copySuccess ? 'Email tersalin!' : 'Klik untuk menyalin email'"
          >
            {{ copySuccess ? 'Email tersalin!' : 'jihanaulia2408@gmail.com' }}
          </button>
        </div>

        <div class="header-right">
          <button
            v-if="isAdminAuthorized"
            @click="openAdminModal"
            class="pill-action-btn admin-pill-btn"
            aria-label="Buka Panel Admin"
          >
            Admin ({{ certificates.length }})
          </button>

          <button
            @click="toggleTheme"
            class="icon-circle-btn"
            :aria-label="currentTheme === 'dark' ? 'Ganti ke tema terang' : 'Ganti ke tema gelap'"
            :title="currentTheme === 'dark' ? 'Mode Terang' : 'Mode Gelap'"
          >
            <span v-if="currentTheme === 'dark'" aria-hidden="true">☀</span>
            <span v-else aria-hidden="true">☾</span>
          </button>

          <div class="menu-anchor">
            <button
              @click="isMenuOpen = !isMenuOpen"
              class="icon-circle-btn"
              :aria-expanded="isMenuOpen"
              aria-label="Menu navigasi"
            >
              <span class="hamburger-bars" :class="{ open: isMenuOpen }">
                <span></span>
                <span></span>
              </span>
            </button>

            <Transition name="popover">
              <nav v-if="isMenuOpen" class="floating-nav" aria-label="Navigasi Utama">
                <a href="#bento-overview" @click="isMenuOpen = false" class="floating-nav-link">Ringkasan</a>
                <a href="#workflow" @click="isMenuOpen = false" class="floating-nav-link">Cara Kerja &amp; n8n</a>
                <a href="#projects" @click="isMenuOpen = false" class="floating-nav-link">Proyek Pilihan</a>
                <a href="#skills" @click="isMenuOpen = false" class="floating-nav-link">Keahlian &amp; Sertifikat</a>
                <a href="#contact" @click="isMenuOpen = false" class="floating-nav-link">Kontak</a>
              </nav>
            </Transition>
          </div>
        </div>
      </div>
    </header>

    <main id="main-content" class="page-container">
      <!-- HERO SECTION (Signature Reference Layout) -->
      <section class="hero-section">
        <div class="hero-inner">
          <h1 class="hero-statement">
            <span class="hero-line hero-anim" style="--delay: 0ms">
              <span>Hai, saya</span>
              <span class="inline-avatar-wrap" title="Jihan Aulia">
                <img
                  v-if="!avatarFailed"
                  :src="profileAvatarUrl"
                  alt="Foto profil Jihan Aulia"
                  class="inline-avatar-img"
                  @error="avatarFailed = true"
                />
                <span v-else class="inline-avatar-fallback">JA</span>
              </span>
              <span>Jihan Aulia!</span>
            </span>

            <span class="hero-line hero-anim" style="--delay: 90ms">
              <span class="muted-word">Mahasiswa</span>
              <span>Informatika</span>
              <span class="muted-word">&amp;</span>
            </span>

            <span class="hero-line hero-anim" style="--delay: 180ms">
              <span class="accent-word">Web &amp; Automasi.</span>
              <a href="#contact" class="collab-badge">
                <span>Siap Berkolaborasi</span>
                <span class="collab-arrow" aria-hidden="true">↗</span>
              </a>
            </span>
          </h1>

          <div class="hero-cta-row hero-anim" style="--delay: 260ms">
            <a href="#contact" class="btn-pill-dark">
              <span>Hubungi Saya</span>
            </a>

            <p class="hero-cta-note">
              Mahasiswa S1 Universitas Nusa Mandiri — silakan jelajahi karya pilihan dan alur kerja saya.
            </p>
          </div>
        </div>
      </section>

      <!-- TOP BENTO GRID (3 Columns matching reference cards) -->
      <section
        id="bento-overview"
        class="bento-top-grid reveal-block"
        :class="{ 'is-visible': visibleSections.overview }"
        data-reveal="overview"
      >
        <!-- CARD 1: PENGALAMAN & PENDIDIKAN (Vertical Timeline) -->
        <article class="bento-card experience-card">
          <div class="bento-pill-tag">Pengalaman</div>

          <div class="timeline-scroll-wrap">
            <ul class="timeline-list">
              <li class="timeline-item is-current">
                <span class="tl-dot" aria-hidden="true"></span>
                <div class="tl-body">
                  <div class="tl-title">S1 Informatika · Univ. Nusa Mandiri</div>
                  <div class="tl-meta">Sekarang · Mahasiswa Aktif</div>
                </div>
              </li>

              <li class="timeline-item">
                <span class="tl-dot" aria-hidden="true"></span>
                <div class="tl-body">
                  <div class="tl-title">Digital Support Intern · PT Mafi Global Asia</div>
                  <div class="tl-meta">2025 – 2026 · Magang Industri · n8n &amp; CRM</div>
                </div>
              </li>

              <li class="timeline-item">
                <span class="tl-dot" aria-hidden="true"></span>
                <div class="tl-body">
                  <div class="tl-title">Machine Learning Cohort · Dicoding x DBS</div>
                  <div class="tl-meta">2025 · Full Graduate · Python &amp; SQL</div>
                </div>
              </li>

              <li class="timeline-item">
                <span class="tl-dot" aria-hidden="true"></span>
                <div class="tl-body">
                  <div class="tl-title">Rekayasa Perangkat Lunak · SMK RPL</div>
                  <div class="tl-meta">2025 · Lulusan Terverifikasi · PHP &amp; Laravel</div>
                </div>
              </li>
            </ul>
          </div>
        </article>

        <!-- CARD 2: FANNED STACK SHOWCASE (Matches middle fanned cards!) -->
        <article class="bento-card stack-fan-card">
          <div class="bento-pill-tag">Fokus Keahlian</div>

          <div class="fan-stage" aria-hidden="true">
            <div class="fan-tile fan-left">
              <span class="fan-kicker">WEB</span>
              <strong class="fan-main">Laravel<br />&amp; Vue</strong>
            </div>
            <div class="fan-tile fan-center">
              <span class="fan-kicker">AUTOMATION</span>
              <strong class="fan-main">n8n +<br />WhatsApp</strong>
              <span class="fan-sub-badge">Webhook · CRM</span>
            </div>
            <div class="fan-tile fan-right">
              <span class="fan-kicker">DATA</span>
              <strong class="fan-main">Python<br />&amp; SQL</strong>
            </div>
          </div>

          <div class="stack-fan-footer">
            <div class="stack-fan-title">Automasi &amp; Web Stack</div>
            <a href="#workflow" class="stack-fan-link">
              <span class="orange-play-icon" aria-hidden="true">▶</span>
              <span>Lihat simulasi alur n8n</span>
            </a>
          </div>
        </article>

        <!-- CARD 3: SERTIFIKASI SPOTLIGHT (Matches "What I'm reading" card!) -->
        <article class="bento-card cert-spotlight-card">
          <div class="bento-card-top">
            <div class="bento-pill-tag">Sertifikat</div>
            <div v-if="certificates.length > 1" class="mini-pager">
              <button @click="prevCertSpotlight" class="mini-pager-btn" aria-label="Sertifikat sebelumnya">←</button>
              <span class="mini-pager-count">{{ activeCertIndex + 1 }}/{{ certificates.length }}</span>
              <button @click="nextCertSpotlight" class="mini-pager-btn" aria-label="Sertifikat berikutnya">→</button>
            </div>
          </div>

          <div v-if="activeSpotlightCert" class="cert-spotlight-body">
            <Transition name="fade-slide" mode="out-in">
              <div :key="activeSpotlightCert.id" class="cert-spotlight-copy">
                <h3 class="cert-spot-title">{{ activeSpotlightCert.title }}</h3>
                <p class="cert-spot-issuer">{{ activeSpotlightCert.issuer }}</p>
              </div>
            </Transition>

            <button
              @click="selectCertificate(activeSpotlightCert)"
              class="cert-book-preview"
              title="Klik untuk lihat detail sertifikat"
            >
              <div class="cert-book-spine"></div>
              <div class="cert-book-face">
                <span class="cert-book-year">{{ activeSpotlightCert.year }}</span>
                <span class="cert-book-cat">{{ activeSpotlightCert.category }}</span>
                <span class="cert-book-cta">Lihat detail →</span>
              </div>
            </button>
          </div>

          <div v-else class="empty-inline">
            <span>Belum ada sertifikat.</span>
            <button @click="resetDefaultCertificates" class="inline-text-action">Muat Bawaan</button>
          </div>
        </article>
      </section>

      <!-- SECOND BENTO ROW: LOCATION MAP + INTERACTIVE N8N WORKFLOW ("How I work") -->
      <section
        id="workflow"
        class="bento-mid-grid reveal-block"
        :class="{ 'is-visible': visibleSections.workflow }"
        data-reveal="workflow"
      >
        <!-- LEFT: DEPOK LOCATION MAP CARD -->
        <article class="bento-card map-card">
          <div class="bento-pill-tag floating-map-tag">Lokasi</div>

          <div class="stylized-map" aria-hidden="true">
            <svg viewBox="0 0 320 260" class="map-svg" preserveAspectRatio="xMidYMid slice">
              <g stroke="currentColor" stroke-opacity="0.09" stroke-width="1.2" fill="none">
                <path d="M-10 40 Q 90 55 180 25 T 340 50" />
                <path d="M-10 110 Q 110 95 210 130 T 340 105" />
                <path d="M-10 185 Q 130 210 230 165 T 340 195" />
                <path d="M55 -10 Q 75 90 45 170 T 70 270" />
                <path d="M155 -10 Q 140 105 175 185 T 150 270" />
                <path d="M245 -10 Q 260 110 230 190 T 265 270" />
              </g>
            </svg>

            <div class="map-pin-cluster">
              <span class="map-radar-ring"></span>
              <span class="map-pin-core"></span>
            </div>
          </div>

          <div class="map-caption-bar">
            <strong>Depok, Jawa Barat</strong>
            <span>Univ. Nusa Mandiri · Remote / On-site</span>
          </div>
        </article>

        <!-- RIGHT: INTERACTIVE WORKFLOW ("Cara Kerja · n8n") -->
        <article class="bento-card how-work-card">
          <div class="bento-card-top">
            <div class="bento-pill-tag">Cara Kerja · n8n</div>
            <button
              @click="toggleWorkflowPlayback"
              class="sim-pill-btn"
              :class="{ playing: isWorkflowPlaying }"
            >
              <span v-if="isWorkflowPlaying" class="sim-live-dot" aria-hidden="true"></span>
              <span>{{ isWorkflowPlaying ? 'Jeda Simulasi' : 'Putar Alur Otomatis' }}</span>
            </button>
          </div>

          <div class="wf-progress-rail" aria-hidden="true">
            <div
              class="wf-progress-bar"
              :style="{ width: ((activeWorkflowIndex + 1) / workflowSteps.length) * 100 + '%' }"
            ></div>
          </div>

          <div class="wf-step-pills" role="tablist" aria-label="Tahap Pipeline n8n">
            <button
              v-for="(step, idx) in workflowSteps"
              :key="step.id"
              @click="selectWorkflowStep(idx)"
              class="wf-step-pill"
              :class="{ active: activeWorkflowIndex === idx }"
              role="tab"
              :aria-selected="activeWorkflowIndex === idx"
            >
              <span class="wf-step-num">0{{ idx + 1 }}</span>
              <span>{{ step.shortName }}</span>
            </button>
          </div>

          <Transition name="panel-slide" mode="out-in">
            <div :key="currentWorkflow.id" class="wf-stage-body" role="tabpanel">
              <div class="wf-stage-header">
                <div>
                  <span class="wf-node-badge">{{ currentWorkflow.type }}</span>
                  <h3 class="wf-stage-title">{{ currentWorkflow.name }}</h3>
                </div>
                <p class="wf-stage-impact">{{ currentWorkflow.impact }}</p>
              </div>

              <div class="wf-io-pair">
                <div class="wf-code-card">
                  <div class="wf-code-head">Trigger / Input</div>
                  <pre class="wf-code-pre"><code>{{ currentWorkflow.inputSample }}</code></pre>
                </div>
                <div class="wf-code-card">
                  <div class="wf-code-head">Output Node</div>
                  <pre class="wf-code-pre"><code>{{ currentWorkflow.outputSample }}</code></pre>
                </div>
              </div>
            </div>
          </Transition>
        </article>
      </section>

      <!-- CURATED GITHUB PROJECTS SECTION -->
      <section
        id="projects"
        class="bento-section reveal-block"
        :class="{ 'is-visible': visibleSections.projects }"
        data-reveal="projects"
      >
        <div class="section-toolbar">
          <div>
            <div class="bento-pill-tag section-tag">Proyek Pilihan</div>
            <h2 class="section-heading">Karya Terpilih dari GitHub</h2>
            <p class="section-copy">
              Hanya menampilkan proyek utama yang terkurasi dari
              <a href="https://github.com/Najiann" target="_blank" rel="noopener noreferrer" class="underline-link">@Najiann</a>.
            </p>
          </div>

          <div class="toolbar-controls">
            <div class="filter-capsule" role="tablist" aria-label="Filter Proyek">
              <button
                v-for="f in repoFilters"
                :key="f.id"
                @click="activeRepoFilter = f.id"
                class="capsule-btn"
                :class="{ active: activeRepoFilter === f.id }"
                role="tab"
                :aria-selected="activeRepoFilter === f.id"
              >
                {{ f.label }}
              </button>
            </div>

            <input
              v-model="repoSearchQuery"
              type="search"
              placeholder="Cari proyek..."
              class="pill-search"
              aria-label="Cari proyek pilihan"
            />
          </div>
        </div>

        <div v-if="repoLoading" class="bento-state">
          <div class="spinner" aria-hidden="true"></div>
          <p>Memuat proyek pilihan...</p>
        </div>

        <div v-else-if="repoError" class="bento-state">
          <p>{{ repoError }}</p>
          <button @click="fetchRepositories" class="btn-pill-outline">Muat Ulang</button>
        </div>

        <TransitionGroup
          v-else-if="filteredRepos.length > 0"
          name="card-list"
          tag="div"
          class="projects-bento-grid"
        >
          <article
            v-for="(repo, idx) in filteredRepos"
            :key="repo.id || repo.name"
            class="bento-card project-bento-card"
            :style="{ '--stagger': idx * 50 + 'ms' }"
          >
            <div class="project-card-top">
              <span class="bento-pill-tag mini-tag">{{ repo.language || 'Code' }}</span>
              <span class="project-year">{{ formatYear(repo.updated_at) }}</span>
            </div>

            <h3 class="project-name">{{ formatRepoTitle(repo.name) }}</h3>
            <p class="project-summary">{{ getRepoDescription(repo) }}</p>

            <div class="project-card-bottom">
              <span class="project-slug">{{ repo.name }}</span>
              <a
                :href="repo.html_url"
                target="_blank"
                rel="noopener noreferrer"
                class="project-gh-pill"
              >
                <span>GitHub</span>
                <span class="arrow-hop">↗</span>
              </a>
            </div>
          </article>
        </TransitionGroup>

        <div v-else class="bento-state">
          <p>Tidak ada proyek pilihan yang cocok.</p>
          <button @click="clearRepoFilters" class="btn-pill-outline">Reset Filter</button>
        </div>
      </section>

      <!-- SKILLS & FULL CERTIFICATES BENTO SECTION -->
      <section
        id="skills"
        class="bento-section reveal-block"
        :class="{ 'is-visible': visibleSections.skills }"
        data-reveal="skills"
      >
        <div class="skills-certs-split">
          <!-- LEFT: SKILLS -->
          <div class="bento-card skills-bento-box">
            <div class="bento-card-top wrap-top">
              <div>
                <div class="bento-pill-tag">Keahlian</div>
                <h2 class="bento-sub-heading">Teknologi &amp; Alat</h2>
              </div>

              <div class="filter-capsule" role="tablist" aria-label="Filter Keahlian">
                <button
                  v-for="cat in skillCategories"
                  :key="cat.id"
                  @click="activeSkillCategory = cat.id"
                  class="capsule-btn"
                  :class="{ active: activeSkillCategory === cat.id }"
                  role="tab"
                  :aria-selected="activeSkillCategory === cat.id"
                >
                  {{ cat.label }}
                </button>
              </div>
            </div>

            <TransitionGroup name="card-list" tag="div" class="skills-pill-grid">
              <div
                v-for="(skill, idx) in filteredSkills"
                :key="skill.name"
                class="skill-inner-card"
                :style="{ '--stagger': idx * 35 + 'ms' }"
              >
                <div class="skill-inner-top">
                  <strong>{{ skill.name }}</strong>
                  <span>{{ skill.categoryLabel }}</span>
                </div>
                <p>{{ skill.usage }}</p>
              </div>
            </TransitionGroup>
          </div>

          <!-- RIGHT: ALL CERTIFICATES LIST -->
          <div id="certificates" class="bento-card certs-list-box">
            <div class="bento-card-top">
              <div>
                <div class="bento-pill-tag">Kredensial</div>
                <h2 class="bento-sub-heading">Semua Sertifikat</h2>
              </div>
              <button
                v-if="isAdminAuthorized"
                @click="openAdminModal"
                class="inline-text-action"
              >
                Kelola
              </button>
            </div>

            <div v-if="certificates.length > 0" class="certs-mini-stack">
              <button
                v-for="cert in certificates"
                :key="cert.id"
                @click="selectCertificate(cert)"
                class="cert-list-tile"
              >
                <div class="cert-tile-top">
                  <span class="cert-tile-issuer">{{ cert.issuer }} · {{ cert.year }}</span>
                  <span class="cert-tile-status" :class="cert.statusClass">
                    {{ getCleanStatusLabel(cert) }}
                  </span>
                </div>
                <div class="cert-tile-title">{{ cert.title }}</div>
                <div class="cert-tile-foot">
                  <span>{{ cert.category }}</span>
                  <span class="cert-tile-cue">Detail →</span>
                </div>
              </button>
            </div>

            <div v-else class="empty-inline">
              <p>Belum ada sertifikat tersimpan.</p>
              <button @click="resetDefaultCertificates" class="btn-pill-outline">Muat Bawaan</button>
            </div>
          </div>
        </div>
      </section>

      <!-- CONTACT BENTO CARD -->
      <section
        id="contact"
        class="bento-section reveal-block"
        :class="{ 'is-visible': visibleSections.contact }"
        data-reveal="contact"
      >
        <div class="bento-card contact-bento-card">
          <div class="contact-bento-grid">
            <div class="contact-intro-col">
              <div class="bento-pill-tag">Kontak</div>
              <h2 class="section-heading">Mari Terhubung</h2>
              <p class="section-copy">
                Terbuka untuk peluang magang, full-time, atau kolaborasi automasi n8n dan pengembangan web.
              </p>

              <div class="contact-quick-list">
                <div class="quick-channel">
                  <span class="qc-label">Email</span>
                  <div class="qc-row">
                    <strong>jihanaulia2408@gmail.com</strong>
                    <button @click="copyEmail" class="mini-copy-pill" :class="{ copied: copySuccess }">
                      {{ copySuccess ? 'Tersalin!' : 'Salin' }}
                    </button>
                  </div>
                </div>

                <div class="quick-channel">
                  <span class="qc-label">LinkedIn</span>
                  <a
                    href="https://www.linkedin.com/in/jiannala"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="qc-link"
                  >
                    linkedin.com/in/jiannala ↗
                  </a>
                </div>

                <div class="quick-channel">
                  <span class="qc-label">GitHub</span>
                  <a
                    href="https://github.com/Najiann"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="qc-link"
                  >
                    github.com/Najiann ↗
                  </a>
                </div>
              </div>
            </div>

            <form @submit.prevent="handleContactSubmit" class="contact-form-inner" novalidate>
              <div class="form-row-2">
                <div class="form-group">
                  <label for="contact-name">Nama / Perusahaan *</label>
                  <input
                    id="contact-name"
                    v-model="contactForm.name"
                    type="text"
                    required
                    class="form-control"
                    placeholder="Nama Anda"
                  />
                </div>

                <div class="form-group">
                  <label for="contact-email">Email Anda *</label>
                  <input
                    id="contact-email"
                    v-model="contactForm.email"
                    type="email"
                    required
                    class="form-control"
                    placeholder="nama@domain.com"
                  />
                </div>
              </div>

              <div class="form-group">
                <label for="contact-topic">Kebutuhan *</label>
                <select id="contact-topic" v-model="contactForm.topic" class="form-control">
                  <option value="Rekrutmen Kerja (Full-time / Magang)">Rekrutmen (Full-time / Magang)</option>
                  <option value="Proyek Workflow Automation (n8n)">Automasi Alur Kerja (n8n / CRM / WA)</option>
                  <option value="Pengembangan Aplikasi Web">Pengembangan Aplikasi Web (Laravel / PHP / Vue)</option>
                  <option value="Konsultasi & Lainnya">Pertanyaan Umum</option>
                </select>
              </div>

              <div class="form-group">
                <label for="contact-message">Pesan *</label>
                <textarea
                  id="contact-message"
                  v-model="contactForm.message"
                  rows="3"
                  required
                  class="form-control"
                  placeholder="Tulis pesan singkat atau posisi yang ditawarkan..."
                ></textarea>
              </div>

              <Transition name="fade-slide">
                <div v-if="formFeedback" class="feedback-alert" :class="formFeedback.type">
                  <span>{{ formFeedback.message }}</span>
                  <a
                    v-if="formFeedback.mailtoUrl"
                    :href="formFeedback.mailtoUrl"
                    class="alert-link"
                  >
                    Buka Email ↗
                  </a>
                </div>
              </Transition>

              <div>
                <button type="submit" class="btn-pill-dark">
                  <span>Kirim Pesan →</span>
                </button>
              </div>
            </form>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="site-footer">
      <div class="footer-inner">
        <span>Jihan Aulia · S1 Informatika Universitas Nusa Mandiri</span>
        <div class="footer-links">
          <a href="https://www.linkedin.com/in/jiannala" target="_blank" rel="noopener noreferrer">LinkedIn ↗</a>
          <a href="https://github.com/Najiann" target="_blank" rel="noopener noreferrer">GitHub ↗</a>
          <a href="#">Ke Atas ↑</a>
          <button v-if="isAdminAuthorized" @click="openAdminModal" class="inline-text-action">Panel Admin</button>
        </div>
      </div>
    </footer>

    <!-- MODAL 1: CERTIFICATE DETAIL -->
    <Transition name="modal">
      <div
        v-if="selectedCertificate"
        class="modal-backdrop"
        @click.self="closeCertificateModal"
        @keydown.esc="closeCertificateModal"
        role="dialog"
        aria-modal="true"
        aria-labelledby="cert-modal-title"
      >
        <div class="modal-box">
          <div class="modal-header">
            <div>
              <div class="modal-kicker">{{ selectedCertificate.category }}</div>
              <h3 id="cert-modal-title" class="modal-title">{{ selectedCertificate.title }}</h3>
            </div>
            <button @click="closeCertificateModal" class="modal-close" aria-label="Tutup">✕</button>
          </div>

          <div class="modal-body">
            <div class="modal-kv-list">
              <div class="modal-kv">
                <span>Penerbit</span>
                <strong>{{ selectedCertificate.issuer }}</strong>
              </div>
              <div class="modal-kv">
                <span>Tahun</span>
                <strong>{{ selectedCertificate.year }}</strong>
              </div>
              <div class="modal-kv">
                <span>Status</span>
                <strong :class="selectedCertificate.statusClass">{{ getCleanStatusLabel(selectedCertificate) }}</strong>
              </div>
            </div>

            <p class="modal-desc">{{ selectedCertificate.description }}</p>
            <p class="modal-note">
              {{ selectedCertificate.verificationNote || 'Kredensial dapat divalidasi melalui dokumen institusi terkait.' }}
            </p>

            <div v-if="selectedCertificate.fileUrl">
              <a
                :href="selectedCertificate.fileUrl"
                target="_blank"
                rel="noopener noreferrer"
                class="btn-pill-dark btn-sm-pill"
              >
                Buka Berkas Digital ↗
              </a>
            </div>
          </div>

          <div class="modal-footer">
            <button @click="closeCertificateModal" class="btn-pill-outline">Tutup</button>
          </div>
        </div>
      </div>
    </Transition>

    <!-- MODAL 2: ADMIN PANEL -->
    <Transition name="modal">
      <div
        v-if="isAdminModalOpen"
        class="modal-backdrop"
        @click.self="closeAdminModal"
        @keydown.esc="closeAdminModal"
        role="dialog"
        aria-modal="true"
        aria-labelledby="admin-panel-title"
      >
        <div class="modal-box admin-modal-box">
          <div class="modal-header">
            <div>
              <div class="modal-kicker">Panel Pengelola (localStorage)</div>
              <h3 id="admin-panel-title" class="modal-title">Kelola Portofolio</h3>
            </div>
            <button @click="closeAdminModal" class="modal-close" aria-label="Tutup">✕</button>
          </div>

          <div class="admin-tab-strip">
            <button
              @click="adminTab = 'projects'"
              class="admin-tab-btn"
              :class="{ active: adminTab === 'projects' }"
            >
              Kurasi Proyek GitHub ({{ featuredRepoNames.length }})
            </button>
            <button
              @click="adminTab = 'certificates'"
              class="admin-tab-btn"
              :class="{ active: adminTab === 'certificates' }"
            >
              Sertifikat ({{ certificates.length }})
            </button>
            <button
              @click="adminTab = 'profile'"
              class="admin-tab-btn"
              :class="{ active: adminTab === 'profile' }"
            >
              Foto Profil
            </button>
          </div>

          <div v-if="adminTab === 'projects'" class="modal-body admin-scroll">
            <div class="admin-bar-head">
              <p class="admin-hint">
                Pilih repositori GitHub yang ditampilkan ke publik. Repo latihan yang tidak dicentang akan disembunyikan.
              </p>
              <button @click="resetDefaultFeaturedRepos" class="btn-pill-outline">Reset Bawaan</button>
            </div>

            <div class="repo-curation-list">
              <label
                v-for="repo in allFetchedRepos"
                :key="repo.name"
                class="curation-row"
                :class="{ selected: isRepoFeatured(repo.name) }"
              >
                <input
                  type="checkbox"
                  :checked="isRepoFeatured(repo.name)"
                  @change="toggleFeaturedRepo(repo.name)"
                />
                <div class="curation-info">
                  <div class="curation-name">
                    <strong>{{ repo.name }}</strong>
                    <span class="curation-lang">{{ repo.language || 'Code' }}</span>
                  </div>
                  <div class="curation-desc">{{ getRepoDescription(repo) }}</div>
                </div>
              </label>
            </div>
          </div>

          <div v-else-if="adminTab === 'profile'" class="modal-body admin-scroll">
            <div class="admin-cert-form">
              <h4 class="admin-subhead">Ganti Foto Profil (PFP Discord / Custom)</h4>
              <p class="admin-hint">
                Unggah file gambar PFP Discord kamu atau tempel tautan gambar langsung. Perubahan disimpan lokal di browser.
              </p>

              <div class="form-group">
                <label for="pfp-file-input">Unggah Gambar dari Perangkat</label>
                <input
                  id="pfp-file-input"
                  type="file"
                  accept="image/*"
                  @change="handleAvatarFileChange"
                  class="form-control"
                />
              </div>

              <div class="form-group">
                <label for="pfp-url-input">Atau Tempel URL Gambar</label>
                <input
                  id="pfp-url-input"
                  v-model="avatarUrlInput"
                  type="url"
                  placeholder="https://cdn.discordapp.com/avatars/..."
                  class="form-control"
                />
              </div>

              <div class="admin-bar-head">
                <button @click="saveProfileAvatarUrl" type="button" class="btn-pill-dark btn-sm-pill">Simpan URL</button>
                <button @click="resetProfileAvatar" type="button" class="btn-pill-outline">Sinkronkan Foto GitHub</button>
              </div>
            </div>
          </div>

          <div v-else class="modal-body admin-scroll">
            <form @submit.prevent="addNewCertificate" class="admin-cert-form">
              <h4 class="admin-subhead">Tambah Sertifikat Baru</h4>
              <div class="form-row-2">
                <div class="form-group">
                  <label for="new-cert-title">Judul *</label>
                  <input id="new-cert-title" v-model="newCert.title" type="text" required class="form-control" />
                </div>
                <div class="form-group">
                  <label for="new-cert-issuer">Penerbit *</label>
                  <input id="new-cert-issuer" v-model="newCert.issuer" type="text" required class="form-control" />
                </div>
              </div>

              <div class="form-row-3">
                <div class="form-group">
                  <label for="new-cert-year">Tahun *</label>
                  <input id="new-cert-year" v-model="newCert.year" type="text" required class="form-control" />
                </div>
                <div class="form-group">
                  <label for="new-cert-cat">Kategori *</label>
                  <select id="new-cert-cat" v-model="newCert.category" class="form-control">
                    <option value="Workflow Automation">Workflow Automation</option>
                    <option value="Web Development">Web Development</option>
                    <option value="Machine Learning">Machine Learning</option>
                    <option value="Software Engineering">Software Engineering</option>
                    <option value="Lainnya">Lainnya</option>
                  </select>
                </div>
                <div class="form-group">
                  <label for="new-cert-status">Status *</label>
                  <select id="new-cert-status" v-model="newCert.statusType" class="form-control">
                    <option value="digital">Berkas Digital</option>
                    <option value="physical">Sertifikat Fisik</option>
                    <option value="verified">Terverifikasi</option>
                  </select>
                </div>
              </div>

              <div class="form-group">
                <label for="new-cert-desc">Deskripsi *</label>
                <textarea id="new-cert-desc" v-model="newCert.description" rows="2" required class="form-control"></textarea>
              </div>

              <div class="form-group">
                <label for="new-cert-url">Link Dokumen (Opsional)</label>
                <input id="new-cert-url" v-model="newCert.fileUrl" type="url" placeholder="https://..." class="form-control" />
              </div>

              <div>
                <button type="submit" class="btn-pill-dark btn-sm-pill">Simpan Sertifikat</button>
              </div>
            </form>

            <div class="admin-list-wrap">
              <div class="admin-bar-head">
                <h4 class="admin-subhead">Sertifikat Tersimpan ({{ certificates.length }})</h4>
                <button @click="resetDefaultCertificates" class="inline-text-action">Kembalikan Bawaan</button>
              </div>

              <div class="admin-cert-list">
                <div v-for="c in certificates" :key="c.id" class="admin-cert-row">
                  <div>
                    <strong>{{ c.title }}</strong>
                    <div class="admin-cert-meta">{{ c.issuer }} · {{ c.year }} · {{ getCleanStatusLabel(c) }}</div>
                  </div>
                  <button @click="deleteCertificate(c.id)" class="btn-delete">Hapus</button>
                </div>
              </div>
            </div>
          </div>

          <div class="modal-footer between">
            <button @click="logoutAdmin" class="inline-text-action danger-text">Kunci Mode Admin</button>
            <button @click="closeAdminModal" class="btn-pill-outline">Tutup</button>
          </div>
        </div>
      </div>
    </Transition>

    <!-- MODAL 3: SECRET PIN GATE -->
    <Transition name="modal">
      <div
        v-if="isPinModalOpen"
        class="modal-backdrop"
        @click.self="closePinModal"
        @keydown.esc="closePinModal"
        role="dialog"
        aria-modal="true"
        aria-labelledby="pin-modal-title"
      >
        <div class="modal-box pin-modal-box">
          <div class="modal-header">
            <div>
              <div class="modal-kicker">Autentikasi</div>
              <h3 id="pin-modal-title" class="modal-title">Buka Panel Admin</h3>
            </div>
            <button @click="closePinModal" class="modal-close" aria-label="Tutup">✕</button>
          </div>

          <form @submit.prevent="verifyAdminPin" class="modal-body">
            <div class="form-group">
              <label for="admin-pin-field">PIN Admin</label>
              <input
                id="admin-pin-field"
                v-model="adminPinInput"
                type="password"
                required
                autocomplete="current-password"
                placeholder="Masukkan PIN"
                class="form-control"
                autofocus
              />
            </div>

            <div v-if="pinErrorMsg" class="feedback-alert error">{{ pinErrorMsg }}</div>

            <div class="pin-actions">
              <button type="button" @click="closePinModal" class="btn-pill-outline">Batal</button>
              <button type="submit" class="btn-pill-dark btn-sm-pill">Masuk</button>
            </div>
          </form>
        </div>
      </div>
    </Transition>
  </div>
</template>

<script>
const DEFAULT_FEATURED_REPOS = [
  'seruputKunyah-web',
  'Inventory-Management-System',
  'Stunting_Prediction',
  'Stunting_Model_ML',
  'CosRent',
  'Tripz-bus',
  'project-analisis-sentimen',
  'website-lowongan-pekerjaan'
];

const CURATED_REPO_DESCRIPTIONS = {
  'seruputKunyah-web': 'Website bisnis SeruputKunyah berbasis TypeScript dengan katalog produk dan alur pemesanan.',
  'Inventory-Management-System': 'Sistem manajemen stok barang keluar-masuk dan pelaporan inventaris berbasis Laravel.',
  'Stunting_Prediction': 'Aplikasi web pemantauan gizi dan prediksi risiko stunting balita berbasis parameter antropometri.',
  'Stunting_Model_ML': 'Model klasifikasi machine learning untuk prediksi risiko stunting (Capstone DBS Foundation x Dicoding).',
  'CosRent': 'Platform katalog dan manajemen reservasi sewa kostum berbasis PHP dan MySQL.',
  'Tripz-bus': 'Sistem pemesanan tiket perjalanan bus, jadwal armada, dan manajemen kursi penumpang.',
  'project-analisis-sentimen': 'Analisis sentimen ulasan teks menggunakan pemrosesan bahasa alami (NLP) dengan Python.',
  'website-lowongan-pekerjaan': 'Portal web pencarian lowongan kerja dan pengelolaan lamaran berbasis PHP.',
  'Flower-Image-Classification': 'Model klasifikasi citra bunga menggunakan deep learning berbasis Python.',
  'portoo': 'Website portofolio personal Vue 3 dengan integrasi GitHub API terkurasi dan simulasi alur n8n.'
};

const FALLBACK_REPOSITORIES = [
  {
    id: 201,
    name: 'seruputKunyah-web',
    language: 'TypeScript',
    fork: false,
    updated_at: '2026-10-28T17:36:06Z',
    html_url: 'https://github.com/Najiann/seruputKunyah-web',
    description: CURATED_REPO_DESCRIPTIONS['seruputKunyah-web']
  },
  {
    id: 202,
    name: 'Inventory-Management-System',
    language: 'Blade',
    fork: false,
    updated_at: '2026-10-09T05:42:52Z',
    html_url: 'https://github.com/Najiann/Inventory-Management-System',
    description: CURATED_REPO_DESCRIPTIONS['Inventory-Management-System']
  },
  {
    id: 203,
    name: 'Stunting_Prediction',
    language: 'Blade',
    fork: false,
    updated_at: '2026-07-17T19:07:16Z',
    html_url: 'https://github.com/Najiann/Stunting_Prediction',
    description: CURATED_REPO_DESCRIPTIONS['Stunting_Prediction']
  },
  {
    id: 204,
    name: 'Stunting_Model_ML',
    language: 'Python',
    fork: false,
    updated_at: '2026-07-14T13:34:51Z',
    html_url: 'https://github.com/Najiann/Stunting_Model_ML',
    description: CURATED_REPO_DESCRIPTIONS['Stunting_Model_ML']
  },
  {
    id: 205,
    name: 'CosRent',
    language: 'PHP',
    fork: false,
    updated_at: '2026-03-13T17:31:35Z',
    html_url: 'https://github.com/Najiann/CosRent',
    description: CURATED_REPO_DESCRIPTIONS['CosRent']
  },
  {
    id: 206,
    name: 'Tripz-bus',
    language: 'Blade',
    fork: false,
    updated_at: '2025-10-23T22:11:21Z',
    html_url: 'https://github.com/Najiann/Tripz-bus',
    description: CURATED_REPO_DESCRIPTIONS['Tripz-bus']
  },
  {
    id: 207,
    name: 'project-analisis-sentimen',
    language: 'Jupyter Notebook',
    fork: false,
    updated_at: '2025-04-25T02:57:14Z',
    html_url: 'https://github.com/Najiann/project-analisis-sentimen',
    description: CURATED_REPO_DESCRIPTIONS['project-analisis-sentimen']
  },
  {
    id: 208,
    name: 'website-lowongan-pekerjaan',
    language: 'PHP',
    fork: false,
    updated_at: '2025-06-14T13:10:39Z',
    html_url: 'https://github.com/Najiann/website-lowongan-pekerjaan',
    description: CURATED_REPO_DESCRIPTIONS['website-lowongan-pekerjaan']
  }
];

const DEFAULT_CERTIFICATES = [
  {
    id: 'cert-1',
    title: 'Machine Learning Cohort Graduate',
    issuer: 'Dicoding Indonesia x DBS Foundation',
    year: '2025',
    category: 'Machine Learning',
    statusType: 'physical',
    statusLabel: 'Sertifikat Fisik',
    statusClass: 'status-pending',
    description: 'Menyelesaikan program intensif machine learning dengan Python, SQL, serta proyek akhir klasifikasi risiko stunting.',
    verificationNote: 'Lulusan program DBS Foundation Coding Camp 2025 (Track Machine Learning Engineer).',
    fileUrl: ''
  },
  {
    id: 'cert-2',
    title: 'Sertifikasi Kompetensi Kejuruan RPL',
    issuer: 'LSP / BNSP',
    year: '2025',
    category: 'Software Engineering',
    statusType: 'physical',
    statusLabel: 'Sertifikat Fisik',
    statusClass: 'status-pending',
    description: 'Uji kompetensi resmi pemrograman terstruktur, pengembangan web, basis data relasional, dan Git.',
    verificationNote: 'Sertifikat kompetensi keahlian Rekayasa Perangkat Lunak bidang Teknologi Informasi.',
    fileUrl: ''
  },
  {
    id: 'cert-3',
    title: 'Digital Support & Workflow Automation',
    issuer: 'PT Mafi Global Asia',
    year: '2026',
    category: 'Workflow Automation',
    statusType: 'verified',
    statusLabel: 'Terverifikasi',
    statusClass: 'status-verified',
    description: 'Praktik industri pengembangan automasi n8n, sinkronisasi CRM, bot WhatsApp, dan optimasi WordPress.',
    verificationNote: 'Surat keterangan praktik industri periode 2025 sampai 2026 di PT Mafi Global Asia.',
    fileUrl: ''
  }
];

const DEFAULT_AVATAR_URL = 'https://github.com/Najiann.png'

export default {
  name: 'App',
  data() {
    return {
      currentTheme: 'light',
      isMenuOpen: false,
      avatarFailed: false,
      profileAvatarUrl: DEFAULT_AVATAR_URL,
      avatarUrlInput: '',

      // Scroll & Reveal State
      scrollY: 0,
      scrollProgress: 0,
      revealObserver: null,
      visibleSections: {
        overview: false,
        workflow: false,
        projects: false,
        skills: false,
        contact: false
      },

      // Spotlight Certificate Index
      activeCertIndex: 0,

      // Workflow Pipeline
      activeWorkflowIndex: 0,
      isWorkflowPlaying: false,
      workflowTimer: null,
      workflowSteps: [
        {
          id: 'step-webhook',
          shortName: 'Webhook',
          name: 'Webhook Event Pesanan',
          type: 'HTTP POST Trigger',
          description: 'Menangkap data transaksi secara real-time saat pelanggan mengirimkan formulir pesanan.',
          inputSample: 'POST /webhook/order\n{\n  "order_id": "ORD-9421",\n  "phone": "6281234567890"\n}',
          outputSample: '{\n  "status": "accepted",\n  "event": "ORDER_QUEUED"\n}',
          impact: 'Merespons pesanan otomatis dalam hitungan milidetik.'
        },
        {
          id: 'step-transform',
          shortName: 'Validasi',
          name: 'Normalisasi & Validasi JSON',
          type: 'Code Node (JS)',
          description: 'Membersihkan format nomor WhatsApp (08 ke 628) dan memvalidasi payload sebelum disimpan.',
          inputSample: 'const phone = normalize(item.phone);\nreturn { valid: true, phone };',
          outputSample: '{\n  "is_valid": true,\n  "phone": "6281234567890"\n}',
          impact: 'Mencegah pesan gagal terkirim akibat format nomor salah.'
        },
        {
          id: 'step-crm',
          shortName: 'Sinkron CRM',
          name: 'Pembaruan CRM & Stok',
          type: 'Database & Sheet Sync',
          description: 'Menyimpan log transaksi ke tabel CRM serta memperbarui status stok secara terpusat.',
          inputSample: 'UPSERT INTO orders\nSET status = "awaiting_payment"\nWHERE id = "ORD-9421";',
          outputSample: '{\n  "crm_updated": true,\n  "inventory_synced": true\n}',
          impact: 'Tim operasional melihat status stok dan pesanan yang seragam.'
        },
        {
          id: 'step-broadcast',
          shortName: 'Notifikasi WA',
          name: 'Broadcast WhatsApp Otomatis',
          type: 'WhatsApp Gateway',
          description: 'Mengirimkan rincian tagihan dan instruksi pembayaran langsung ke WhatsApp pelanggan.',
          inputSample: 'SEND_TEMPLATE {\n  "to": "6281234567890",\n  "order_id": "ORD-9421"\n}',
          outputSample: '{\n  "status": "DELIVERED",\n  "latency_ms": 340\n}',
          impact: 'Pembeli menerima invoice instan tanpa proses manual.'
        }
      ],

      // Skills
      activeSkillCategory: 'all',
      skillCategories: [
        { id: 'all', label: 'Semua' },
        { id: 'automation', label: 'Automasi' },
        { id: 'web', label: 'Web' },
        { id: 'data', label: 'Data & ML' }
      ],
      skillsList: [
        { name: 'n8n Workflow', category: 'automation', categoryLabel: 'Automasi', usage: 'Pipeline bisnis, webhook & sinkronisasi CRM' },
        { name: 'WhatsApp Gateway', category: 'automation', categoryLabel: 'Automasi', usage: 'Broadcast otomatis & pengingat tagihan' },
        { name: 'REST API & Webhook', category: 'automation', categoryLabel: 'Automasi', usage: 'Integrasi layanan pihak ketiga real-time' },
        { name: 'Laravel & Blade', category: 'web', categoryLabel: 'Web', usage: 'Aplikasi web MVC, autentikasi & CRUD rapi' },
        { name: 'PHP & CodeIgniter', category: 'web', categoryLabel: 'Web', usage: 'Sistem informasi & database relasional' },
        { name: 'Vue 3 & TypeScript', category: 'web', categoryLabel: 'Web', usage: 'Antarmuka web interaktif & responsif' },
        { name: 'MySQL & SQL', category: 'data', categoryLabel: 'Data & ML', usage: 'Perancangan skema & optimasi kueri data' },
        { name: 'Python & ML', category: 'data', categoryLabel: 'Data & ML', usage: 'Analisis data, Pandas & model klasifikasi' },
        { name: 'Git & WordPress SEO', category: 'web', categoryLabel: 'Web', usage: 'Version control kolaboratif & manajemen CMS' }
      ],

      // Admin & Certificates
      isAdminAuthorized: false,
      isPinModalOpen: false,
      adminPinInput: '',
      pinErrorMsg: '',
      monogramClickCount: 0,
      monogramTimer: null,
      adminTab: 'projects',
      certificates: [],
      selectedCertificate: null,
      isAdminModalOpen: false,
      newCert: {
        title: '',
        issuer: '',
        year: '2026',
        category: 'Workflow Automation',
        statusType: 'physical',
        description: '',
        fileUrl: ''
      },

      // Curated GitHub Projects
      allFetchedRepos: [],
      featuredRepoNames: [...DEFAULT_FEATURED_REPOS],
      repoLoading: true,
      repoError: null,
      activeRepoFilter: 'all',
      repoSearchQuery: '',
      repoFilters: [
        { id: 'all', label: 'Semua' },
        { id: 'web', label: 'Web & Aplikasi' },
        { id: 'ml', label: 'Data & ML' }
      ],

      // Contact
      contactForm: {
        name: '',
        email: '',
        topic: 'Rekrutmen Kerja (Full-time / Magang)',
        message: ''
      },
      formFeedback: null,
      copySuccess: false
    }
  },
  computed: {
    currentWorkflow() {
      return this.workflowSteps[this.activeWorkflowIndex] || this.workflowSteps[0]
    },
    activeSpotlightCert() {
      if (!this.certificates.length) return null
      return this.certificates[this.activeCertIndex % this.certificates.length]
    },
    filteredSkills() {
      if (this.activeSkillCategory === 'all') return this.skillsList
      return this.skillsList.filter(s => s.category === this.activeSkillCategory)
    },
    curatedRepos() {
      const featuredSet = new Set(this.featuredRepoNames.map(n => n.toLowerCase()))
      return this.allFetchedRepos.filter(r => featuredSet.has((r.name || '').toLowerCase()))
    },
    filteredRepos() {
      let list = this.curatedRepos

      if (this.activeRepoFilter === 'web') {
        list = list.filter(r => {
          const lang = (r.language || '').toLowerCase()
          return (
            lang.includes('php') ||
            lang.includes('blade') ||
            lang.includes('typescript') ||
            lang.includes('vue') ||
            lang.includes('javascript')
          )
        })
      } else if (this.activeRepoFilter === 'ml') {
        list = list.filter(r => {
          const lang = (r.language || '').toLowerCase()
          const name = (r.name || '').toLowerCase()
          return (
            lang.includes('python') ||
            lang.includes('jupyter') ||
            name.includes('ml') ||
            name.includes('sentimen') ||
            name.includes('classification')
          )
        })
      }

      if (this.repoSearchQuery.trim()) {
        const q = this.repoSearchQuery.toLowerCase()
        list = list.filter(r => {
          const title = this.formatRepoTitle(r.name).toLowerCase()
          const lang = (r.language || '').toLowerCase()
          const desc = this.getRepoDescription(r).toLowerCase()
          return title.includes(q) || lang.includes(q) || desc.includes(q)
        })
      }

      return list
    }
  },
  mounted() {
    this.initTheme()
    this.loadProfileAvatar()
    this.fetchGithubProfile()
    this.checkAdminAccess()
    this.loadFeaturedReposPreference()
    this.loadCertificates()
    this.fetchRepositories()
    this.setupScrollReveal()
    this.handleScroll()
    window.addEventListener('scroll', this.handleScroll, { passive: true })
    window.addEventListener('keydown', this.handleGlobalKeydown)
  },
  beforeUnmount() {
    window.removeEventListener('scroll', this.handleScroll)
    window.removeEventListener('keydown', this.handleGlobalKeydown)
    if (this.monogramTimer) clearTimeout(this.monogramTimer)
    if (this.workflowTimer) clearInterval(this.workflowTimer)
    if (this.revealObserver) this.revealObserver.disconnect()
  },
  methods: {
    // Scroll Progress & Reveal
    handleScroll() {
      this.scrollY = window.scrollY || 0
      const docHeight = document.documentElement.scrollHeight - window.innerHeight
      this.scrollProgress = docHeight > 0 ? Math.min(100, Math.max(0, (this.scrollY / docHeight) * 100)) : 0
    },
    setupScrollReveal() {
      if (!('IntersectionObserver' in window)) {
        Object.keys(this.visibleSections).forEach(k => {
          this.visibleSections[k] = true
        })
        return
      }

      this.revealObserver = new IntersectionObserver(
        entries => {
          entries.forEach(entry => {
            if (entry.isIntersecting) {
              const key = entry.target.getAttribute('data-reveal')
              if (key && key in this.visibleSections) {
                this.visibleSections[key] = true
              }
              this.revealObserver.unobserve(entry.target)
            }
          })
        },
        { threshold: 0.1, rootMargin: '0px 0px -30px 0px' }
      )

      this.$nextTick(() => {
        document.querySelectorAll('[data-reveal]').forEach(el => {
          this.revealObserver.observe(el)
        })
      })
    },

    // Spotlight Certificate Pager
    nextCertSpotlight() {
      if (!this.certificates.length) return
      this.activeCertIndex = (this.activeCertIndex + 1) % this.certificates.length
    },
    prevCertSpotlight() {
      if (!this.certificates.length) return
      this.activeCertIndex = (this.activeCertIndex - 1 + this.certificates.length) % this.certificates.length
    },

    // Interactive Workflow Playback
    selectWorkflowStep(idx) {
      this.activeWorkflowIndex = idx
      if (this.isWorkflowPlaying) {
        this.stopWorkflowPlayback()
      }
    },
    toggleWorkflowPlayback() {
      if (this.isWorkflowPlaying) {
        this.stopWorkflowPlayback()
      } else {
        this.isWorkflowPlaying = true
        this.workflowTimer = setInterval(() => {
          this.activeWorkflowIndex = (this.activeWorkflowIndex + 1) % this.workflowSteps.length
        }, 2500)
      }
    },
    stopWorkflowPlayback() {
      this.isWorkflowPlaying = false
      if (this.workflowTimer) {
        clearInterval(this.workflowTimer)
        this.workflowTimer = null
      }
    },

    // Secret Admin Gate
    checkAdminAccess() {
      const params = new URLSearchParams(window.location.search)
      const adminParam = params.get('admin') || params.get('secret')
      if (adminParam === 'jihan' || adminParam === 'jihan2026' || adminParam === 'secret') {
        this.isAdminAuthorized = true
        localStorage.setItem('jihan_admin_auth', 'true')
        const cleanPath = window.location.pathname + window.location.hash
        window.history.replaceState({}, document.title, cleanPath)
        return
      }

      if (localStorage.getItem('jihan_admin_auth') === 'true') {
        this.isAdminAuthorized = true
      }
    },
    handleGlobalKeydown(e) {
      if ((e.ctrlKey || e.metaKey) && e.shiftKey && (e.key === 'A' || e.key === 'a')) {
        e.preventDefault()
        this.isPinModalOpen = true
        this.pinErrorMsg = ''
      }
    },
    handleMonogramClick() {
      this.monogramClickCount++
      if (this.monogramTimer) clearTimeout(this.monogramTimer)
      this.monogramTimer = setTimeout(() => {
        this.monogramClickCount = 0
      }, 3000)

      if (this.monogramClickCount >= 5) {
        this.monogramClickCount = 0
        this.isPinModalOpen = true
        this.pinErrorMsg = ''
      }
    },
    verifyAdminPin() {
      const pin = this.adminPinInput.trim()
      if (pin === 'jihan2026' || pin === 'admin2026' || pin === 'jihan') {
        this.isAdminAuthorized = true
        localStorage.setItem('jihan_admin_auth', 'true')
        this.isPinModalOpen = false
        this.adminPinInput = ''
        this.pinErrorMsg = ''
        this.openAdminModal()
      } else {
        this.pinErrorMsg = 'PIN salah. Akses ditolak.'
      }
    },
    closePinModal() {
      this.isPinModalOpen = false
      this.adminPinInput = ''
      this.pinErrorMsg = ''
    },
    logoutAdmin() {
      this.isAdminAuthorized = false
      localStorage.removeItem('jihan_admin_auth')
      this.closeAdminModal()
    },

    // Theme
    initTheme() {
      const saved = localStorage.getItem('jihan_portfolio_theme_v2')
      if (saved === 'light' || saved === 'dark') {
        this.currentTheme = saved
      } else {
        this.currentTheme = 'light'
      }
      document.documentElement.setAttribute('data-theme', this.currentTheme)
    },
    toggleTheme() {
      this.currentTheme = this.currentTheme === 'dark' ? 'light' : 'dark'
      document.documentElement.setAttribute('data-theme', this.currentTheme)
      localStorage.setItem('jihan_portfolio_theme_v2', this.currentTheme)
    },

    // Profile Avatar (Auto-sync with GitHub + Optional Custom Override)
    loadProfileAvatar() {
      try {
        const saved = localStorage.getItem('jihan_custom_pfp')
        if (saved && saved.trim()) {
          this.profileAvatarUrl = saved
          this.avatarFailed = false
          if (saved.startsWith('http')) {
            this.avatarUrlInput = saved
          }
          return
        }
      } catch (e) {
        console.warn('Gagal memuat foto profil:', e)
      }
      this.profileAvatarUrl = DEFAULT_AVATAR_URL
    },
    async fetchGithubProfile() {
      try {
        const hasCustom = localStorage.getItem('jihan_custom_pfp')
        if (hasCustom && hasCustom.trim()) return

        const response = await fetch('https://api.github.com/users/Najiann')
        if (!response.ok) return
        const data = await response.json()
        if (data && data.avatar_url) {
          this.profileAvatarUrl = data.avatar_url
          this.avatarFailed = false
        }
      } catch (e) {
        console.warn('Menggunakan tautan langsung foto GitHub:', e)
      }
    },
    saveProfileAvatarUrl() {
      const url = this.avatarUrlInput.trim()
      if (!url) return
      this.profileAvatarUrl = url
      this.avatarFailed = false
      try {
        localStorage.setItem('jihan_custom_pfp', url)
      } catch (e) {
        console.error('Gagal menyimpan URL foto profil:', e)
      }
    },
    handleAvatarFileChange(e) {
      const file = e.target.files && e.target.files[0]
      if (!file) return
      const reader = new FileReader()
      reader.onload = () => {
        if (typeof reader.result === 'string') {
          this.profileAvatarUrl = reader.result
          this.avatarFailed = false
          try {
            localStorage.setItem('jihan_custom_pfp', reader.result)
          } catch (err) {
            console.error('Ukuran gambar terlalu besar untuk penyimpanan lokal:', err)
          }
        }
      }
      reader.readAsDataURL(file)
    },
    resetProfileAvatar() {
      this.profileAvatarUrl = DEFAULT_AVATAR_URL
      this.avatarUrlInput = ''
      this.avatarFailed = false
      localStorage.removeItem('jihan_custom_pfp')
      this.fetchGithubProfile()
    },

    // GitHub Curation Management
    loadFeaturedReposPreference() {
      try {
        const stored = localStorage.getItem('jihan_featured_repos')
        if (stored) {
          const parsed = JSON.parse(stored)
          if (Array.isArray(parsed) && parsed.length > 0) {
            this.featuredRepoNames = parsed
            return
          }
        }
      } catch (e) {
        console.warn('Gagal memuat daftar repo pilihan:', e)
      }
      this.featuredRepoNames = [...DEFAULT_FEATURED_REPOS]
    },
    saveFeaturedReposPreference() {
      try {
        localStorage.setItem('jihan_featured_repos', JSON.stringify(this.featuredRepoNames))
      } catch (e) {
        console.error('Gagal menyimpan pilihan repo:', e)
      }
    },
    isRepoFeatured(name) {
      return this.featuredRepoNames.some(n => n.toLowerCase() === (name || '').toLowerCase())
    },
    toggleFeaturedRepo(name) {
      if (this.isRepoFeatured(name)) {
        this.featuredRepoNames = this.featuredRepoNames.filter(n => n.toLowerCase() !== name.toLowerCase())
      } else {
        this.featuredRepoNames.push(name)
      }
      this.saveFeaturedReposPreference()
    },
    resetDefaultFeaturedRepos() {
      this.featuredRepoNames = [...DEFAULT_FEATURED_REPOS]
      this.saveFeaturedReposPreference()
    },

    // Certificates
    getCleanStatusLabel(cert) {
      if (!cert) return 'Terverifikasi'
      const label = cert.statusLabel || ''
      if (label.includes('Digital') || cert.statusType === 'digital') return 'Berkas Digital'
      if (label.includes('Fisik') || cert.statusType === 'physical') return 'Sertifikat Fisik'
      if (label.includes('Magang') || label.includes('Verifikasi') || cert.statusType === 'verified') return 'Terverifikasi'
      return label.replace(/[\[\]]/g, '').trim() || 'Terverifikasi'
    },
    loadCertificates() {
      try {
        const stored = localStorage.getItem('jihan_portfolio_certificates')
        if (stored) {
          const parsed = JSON.parse(stored)
          if (Array.isArray(parsed) && parsed.length > 0) {
            this.certificates = parsed.map(c => ({
              ...c,
              statusLabel: this.getCleanStatusLabel(c)
            }))
            return
          }
        }
      } catch (e) {
        console.warn('Gagal membaca sertifikat:', e)
      }
      this.certificates = [...DEFAULT_CERTIFICATES]
      this.saveCertificates()
    },
    saveCertificates() {
      try {
        localStorage.setItem('jihan_portfolio_certificates', JSON.stringify(this.certificates))
      } catch (e) {
        console.error('Gagal menyimpan sertifikat:', e)
      }
    },
    resetDefaultCertificates() {
      this.certificates = [...DEFAULT_CERTIFICATES]
      this.activeCertIndex = 0
      this.saveCertificates()
    },
    selectCertificate(cert) {
      this.selectedCertificate = cert
    },
    closeCertificateModal() {
      this.selectedCertificate = null
    },
    openAdminModal() {
      this.isAdminModalOpen = true
    },
    closeAdminModal() {
      this.isAdminModalOpen = false
    },
    addNewCertificate() {
      if (!this.newCert.title.trim() || !this.newCert.issuer.trim()) return

      let statusLabel = 'Sertifikat Fisik'
      let statusClass = 'status-pending'

      if (this.newCert.statusType === 'digital') {
        statusLabel = 'Berkas Digital'
        statusClass = 'status-digital'
      } else if (this.newCert.statusType === 'verified') {
        statusLabel = 'Terverifikasi'
        statusClass = 'status-verified'
      }

      this.certificates.unshift({
        id: 'cert-' + Date.now(),
        title: this.newCert.title.trim(),
        issuer: this.newCert.issuer.trim(),
        year: this.newCert.year.trim() || '2026',
        category: this.newCert.category,
        statusType: this.newCert.statusType,
        statusLabel,
        statusClass,
        description: this.newCert.description.trim(),
        verificationNote: 'Diperbarui via Panel Admin Portofolio.',
        fileUrl: this.newCert.fileUrl.trim()
      })
      this.activeCertIndex = 0
      this.saveCertificates()

      this.newCert = {
        title: '',
        issuer: '',
        year: '2026',
        category: 'Workflow Automation',
        statusType: 'physical',
        description: '',
        fileUrl: ''
      }
    },
    deleteCertificate(id) {
      this.certificates = this.certificates.filter(c => c.id !== id)
      this.activeCertIndex = 0
      this.saveCertificates()
      if (this.selectedCertificate && this.selectedCertificate.id === id) {
        this.selectedCertificate = null
      }
    },

    // GitHub API Fetching
    async fetchRepositories() {
      this.repoLoading = true
      this.repoError = null

      try {
        const response = await fetch('https://api.github.com/users/Najiann/repos?sort=updated&per_page=100')
        if (!response.ok) {
          throw new Error('Gagal memuat data dari GitHub API')
        }

        const data = await response.json()
        if (Array.isArray(data) && data.length > 0) {
          this.allFetchedRepos = data.filter(repo => !repo.fork && repo.name !== 'Najiann')
        } else {
          this.allFetchedRepos = FALLBACK_REPOSITORIES
        }
      } catch (err) {
        console.warn('Menggunakan data repositori pilihan lokal:', err)
        this.allFetchedRepos = FALLBACK_REPOSITORIES
      } finally {
        this.repoLoading = false
      }
    },
    formatRepoTitle(name) {
      if (!name) return 'Proyek'
      return name
        .replace(/[-_]/g, ' ')
        .split(' ')
        .map(w => w.charAt(0).toUpperCase() + w.slice(1))
        .join(' ')
    },
    formatYear(iso) {
      if (!iso) return '2026'
      return new Date(iso).getFullYear()
    },
    getRepoDescription(repo) {
      if (repo.description && repo.description.trim()) {
        return repo.description
      }
      if (CURATED_REPO_DESCRIPTIONS[repo.name]) {
        return CURATED_REPO_DESCRIPTIONS[repo.name]
      }
      return 'Proyek ' + (repo.language || 'software') + ' terkurasi di @Najiann.'
    },
    clearRepoFilters() {
      this.activeRepoFilter = 'all'
      this.repoSearchQuery = ''
    },

    // Contact
    async copyEmail() {
      try {
        await navigator.clipboard.writeText('jihanaulia2408@gmail.com')
        this.copySuccess = true
        setTimeout(() => {
          this.copySuccess = false
        }, 2500)
      } catch (err) {
        this.copySuccess = false
      }
    },
    handleContactSubmit() {
      if (!this.contactForm.name.trim() || !this.contactForm.email.trim() || !this.contactForm.message.trim()) {
        this.formFeedback = {
          type: 'error',
          message: 'Mohon lengkapi semua kolom sebelum mengirim.'
        }
        return
      }

      const subject = encodeURIComponent('[Portofolio] ' + this.contactForm.topic + ' - ' + this.contactForm.name)
      const body = encodeURIComponent(
        'Halo Jihan,\n\n' +
        'Nama: ' + this.contactForm.name + '\n' +
        'Email: ' + this.contactForm.email + '\n' +
        'Kebutuhan: ' + this.contactForm.topic + '\n\n' +
        this.contactForm.message + '\n'
      )

      const mailtoUrl = `mailto:jihanaulia2408@gmail.com?subject=${subject}&body=${body}`
      window.location.href = mailtoUrl

      this.formFeedback = {
        type: 'success',
        message: 'Draf pesan siap dikirim ke jihanaulia2408@gmail.com.',
        mailtoUrl
      }

      this.contactForm = {
        name: '',
        email: '',
        topic: 'Rekrutmen Kerja (Full-time / Magang)',
        message: ''
      }
    }
  }
}
</script>

<style scoped>
.portfolio-root {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background-color: var(--bg-page);
  color: var(--text-primary);
  position: relative;
  overflow-x: hidden;
}

.skip-link {
  position: absolute;
  top: -60px;
  left: 20px;
  background: var(--btn-dark);
  color: var(--btn-dark-ink);
  padding: 8px 14px;
  font-weight: 600;
  border-radius: var(--radius-pill);
  z-index: 9999;
}
.skip-link:focus {
  top: 16px;
}

.scroll-progress-track {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  height: 2.5px;
  z-index: 200;
  background: transparent;
}
.scroll-progress-fill {
  height: 100%;
  background: var(--accent);
  transition: width 0.1s linear;
}

/* HEADER (Clean Reference Bar) */
.site-header {
  position: sticky;
  top: 0;
  z-index: 120;
  background: color-mix(in srgb, var(--bg-page) 86%, transparent);
  backdrop-filter: blur(12px);
  transition: box-shadow 0.25s ease;
}
.site-header.scrolled {
  box-shadow: 0 1px 0 var(--border-color);
}

.header-inner {
  max-width: 1000px;
  margin: 0 auto;
  padding: 1.25rem 1.5rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
}

.header-left {
  display: flex;
  align-items: center;
  gap: 0.85rem;
}

.header-avatar-btn {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  padding: 2px;
  background: var(--bg-surface);
  border: 1.5px solid var(--border-strong);
  box-shadow: var(--shadow-xs);
  overflow: hidden;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  transition: transform 0.28s cubic-bezier(0.34, 1.56, 0.64, 1), border-color 0.2s ease, box-shadow 0.2s ease;
}
.header-avatar-btn:hover {
  transform: scale(1.08) rotate(-4deg);
  border-color: var(--accent);
  box-shadow: 0 6px 16px var(--accent-glow);
}

.header-avatar-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 50%;
}

.header-avatar-fallback {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  background: var(--btn-dark);
  color: var(--btn-dark-ink);
  font-family: var(--font-display);
  font-size: 0.72rem;
  font-weight: 700;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.header-email-link {
  font-size: 0.9rem;
  font-weight: 500;
  color: var(--text-primary);
  text-decoration: underline;
  text-decoration-color: var(--border-strong);
  text-underline-offset: 4px;
  transition: color 0.18s ease, text-decoration-color 0.18s ease;
}
.header-email-link:hover {
  color: var(--accent);
  text-decoration-color: var(--accent);
}

.header-right {
  display: flex;
  align-items: center;
  gap: 0.6rem;
}

.pill-action-btn {
  padding: 0.42rem 0.9rem;
  border-radius: var(--radius-pill);
  font-size: 0.8rem;
  font-weight: 600;
  border: 1px solid var(--border-color);
  background: var(--bg-surface);
  color: var(--text-primary);
  box-shadow: var(--shadow-xs);
  transition: transform 0.2s ease, border-color 0.2s ease;
}
.admin-pill-btn {
  color: var(--accent);
  border-color: var(--accent-border);
}
.pill-action-btn:hover {
  transform: translateY(-1px);
  border-color: var(--accent);
}

.icon-circle-btn {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: var(--bg-surface);
  border: 1px solid var(--border-color);
  color: var(--text-primary);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-size: 0.95rem;
  box-shadow: var(--shadow-xs);
  transition: transform 0.2s cubic-bezier(0.22, 1, 0.36, 1), border-color 0.2s ease, box-shadow 0.2s ease;
}
.icon-circle-btn:hover {
  transform: translateY(-1px) scale(1.04);
  border-color: var(--border-strong);
  box-shadow: var(--shadow-sm);
}

.hamburger-bars {
  width: 15px;
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.hamburger-bars span {
  display: block;
  width: 100%;
  height: 1.8px;
  border-radius: 2px;
  background: var(--text-primary);
  transition: transform 0.22s ease;
}
.hamburger-bars.open span:first-child {
  transform: translateY(3px) rotate(45deg);
}
.hamburger-bars.open span:last-child {
  transform: translateY(-3px) rotate(-45deg);
}

.menu-anchor {
  position: relative;
}

.floating-nav {
  position: absolute;
  top: calc(100% + 10px);
  right: 0;
  width: 220px;
  background: var(--bg-surface);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-md);
  padding: 0.5rem;
  display: flex;
  flex-direction: column;
  z-index: 150;
}

.floating-nav-link {
  padding: 0.62rem 0.85rem;
  border-radius: var(--radius-sm);
  font-size: 0.88rem;
  font-weight: 600;
  color: var(--text-primary);
  transition: background-color 0.16s ease, color 0.16s ease, transform 0.16s ease;
}
.floating-nav-link:hover {
  background: var(--bg-card);
  color: var(--accent);
  transform: translateX(3px);
}

.popover-enter-active,
.popover-leave-active {
  transition: opacity 0.18s ease, transform 0.2s cubic-bezier(0.22, 1, 0.36, 1);
}
.popover-enter-from,
.popover-leave-to {
  opacity: 0;
  transform: translateY(-6px) scale(0.96);
}

/* CONTAINER */
.page-container {
  flex: 1;
  max-width: 1000px;
  width: 100%;
  margin: 0 auto;
  padding: 1.5rem 1.5rem 5rem;
}

/* HERO SECTION */
.hero-section {
  padding: 2.25rem 0 3.75rem;
}

.hero-inner {
  max-width: 720px;
  margin: 0 auto;
}

.hero-statement {
  font-family: var(--font-display);
  font-size: clamp(2.15rem, 4.9vw, 3.35rem);
  font-weight: 700;
  letter-spacing: -0.04em;
  line-height: 1.18;
  color: var(--text-primary);
  margin-bottom: 1.85rem;
}

.hero-line {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 0.22em;
}

.muted-word {
  color: var(--text-muted);
  font-weight: 600;
}

.accent-word {
  color: var(--accent);
}

.inline-avatar-wrap {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 1.15em;
  height: 1.15em;
  border-radius: 0.28em;
  background: var(--bg-surface);
  padding: 3px;
  box-shadow: 0 8px 22px rgba(0, 0, 0, 0.14);
  transform: rotate(-4deg);
  transition: transform 0.32s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.32s ease;
  vertical-align: middle;
  margin: 0 0.05em;
}
.inline-avatar-wrap:hover {
  transform: rotate(3deg) scale(1.1);
  box-shadow: 0 12px 26px rgba(0, 0, 0, 0.18);
}

.inline-avatar-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 0.2em;
  filter: grayscale(100%) contrast(1.06);
  transition: filter 0.3s ease;
}
.inline-avatar-wrap:hover .inline-avatar-img {
  filter: grayscale(0%) contrast(1);
}

.inline-avatar-fallback {
  width: 100%;
  height: 100%;
  border-radius: 0.2em;
  background: var(--btn-dark);
  color: var(--btn-dark-ink);
  font-size: 0.45em;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.collab-badge {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.34rem 0.9rem;
  border-radius: var(--radius-pill);
  border: 1px solid var(--border-strong);
  background: var(--bg-surface);
  box-shadow: var(--shadow-xs);
  font-family: var(--font-sans);
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: -0.01em;
  color: var(--text-primary);
  margin-left: 0.4rem;
  vertical-align: middle;
  transition: transform 0.22s cubic-bezier(0.34, 1.56, 0.64, 1), border-color 0.2s ease, color 0.2s ease;
}
.collab-badge:hover {
  transform: translateY(-2px);
  border-color: var(--accent);
}
.collab-arrow {
  color: var(--accent);
  transition: transform 0.2s ease;
}
.collab-badge:hover .collab-arrow {
  transform: translate(2px, -2px);
}

.hero-anim {
  opacity: 0;
  transform: translateY(18px);
  animation: hero-rise 0.6s cubic-bezier(0.22, 1, 0.36, 1) forwards;
  animation-delay: var(--delay, 0ms);
}

@keyframes hero-rise {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.hero-cta-row {
  display: flex;
  align-items: center;
  gap: 1.25rem;
  flex-wrap: wrap;
}

.btn-pill-dark {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.85rem 1.75rem;
  border-radius: var(--radius-pill);
  background: var(--btn-dark);
  color: var(--btn-dark-ink);
  font-size: 0.92rem;
  font-weight: 600;
  white-space: nowrap;
  box-shadow: 0 10px 24px -8px rgba(0, 0, 0, 0.35);
  transition: transform 0.24s cubic-bezier(0.34, 1.56, 0.64, 1), background-color 0.2s ease, box-shadow 0.24s ease;
}
.btn-pill-dark:hover {
  background: var(--btn-dark-hover);
  transform: translateY(-2px) scale(1.02);
  box-shadow: 0 14px 28px -8px rgba(0, 0, 0, 0.42);
}
.btn-sm-pill {
  padding: 0.58rem 1.25rem;
  font-size: 0.84rem;
}

.btn-pill-outline {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.52rem 1.15rem;
  border-radius: var(--radius-pill);
  border: 1px solid var(--border-strong);
  background: var(--bg-surface);
  color: var(--text-primary);
  font-size: 0.84rem;
  font-weight: 600;
  transition: border-color 0.2s ease, transform 0.2s ease;
}
.btn-pill-outline:hover {
  border-color: var(--text-primary);
  transform: translateY(-1px);
}

.hero-cta-note {
  font-size: 0.9rem;
  color: var(--text-secondary);
  max-width: 34ch;
  line-height: 1.48;
}

/* SCROLL REVEAL */
.reveal-block {
  opacity: 0;
  transform: translateY(24px);
  transition: opacity 0.65s cubic-bezier(0.22, 1, 0.36, 1),
              transform 0.65s cubic-bezier(0.22, 1, 0.36, 1);
}
.reveal-block.is-visible {
  opacity: 1;
  transform: translateY(0);
}

/* BENTO CARD SYSTEM (Matching Reference Soft Surface + White Pill Tag) */
.bento-card {
  background: var(--bg-card);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-lg);
  padding: 1.35rem;
  box-shadow: var(--shadow-sm);
  transition: transform 0.28s cubic-bezier(0.22, 1, 0.36, 1), box-shadow 0.28s ease, border-color 0.22s ease;
}
.bento-card:hover {
  box-shadow: var(--shadow-md);
  border-color: var(--border-strong);
}

.bento-pill-tag {
  display: inline-flex;
  align-items: center;
  padding: 0.32rem 0.78rem;
  border-radius: var(--radius-pill);
  background: var(--bg-surface);
  border: 1px solid var(--border-subtle);
  box-shadow: var(--shadow-xs);
  font-size: 0.76rem;
  font-weight: 600;
  color: var(--text-primary);
  width: fit-content;
}

.bento-card-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
  margin-bottom: 1rem;
}
.wrap-top {
  flex-wrap: wrap;
}

/* TOP BENTO GRID (3 Columns) */
.bento-top-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.15rem;
  margin-bottom: 1.15rem;
}

/* CARD 1: EXPERIENCE TIMELINE */
.experience-card {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.timeline-scroll-wrap {
  position: relative;
  padding-top: 0.25rem;
}

.timeline-list {
  list-style: none;
  position: relative;
  padding-left: 1.15rem;
  display: flex;
  flex-direction: column;
  gap: 0.95rem;
}
.timeline-list::before {
  content: '';
  position: absolute;
  left: 3.5px;
  top: 6px;
  bottom: 8px;
  width: 1.5px;
  background: var(--border-strong);
}

.timeline-item {
  position: relative;
  transition: transform 0.2s ease;
}
.timeline-item:hover {
  transform: translateX(3px);
}

.tl-dot {
  position: absolute;
  left: -1.15rem;
  top: 6px;
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--text-primary);
  border: 2px solid var(--bg-card);
}
.timeline-item.is-current .tl-dot {
  background: var(--accent);
  box-shadow: 0 0 0 3px var(--accent-soft);
}

.tl-title {
  font-size: 0.84rem;
  font-weight: 700;
  color: var(--text-primary);
  line-height: 1.3;
}

.tl-meta {
  font-size: 0.74rem;
  color: var(--text-muted);
  margin-top: 0.12rem;
}

/* CARD 2: FANNED STACK SHOWCASE */
.stack-fan-card {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 0.85rem;
  overflow: hidden;
}

.fan-stage {
  position: relative;
  height: 158px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-top: 0.2rem;
}

.fan-tile {
  position: absolute;
  width: 112px;
  height: 126px;
  border-radius: 16px;
  padding: 0.85rem;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  box-shadow: 0 12px 26px rgba(0, 0, 0, 0.14);
  transition: transform 0.42s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.3s ease;
}

.fan-left {
  background: #18181b;
  color: #f4f4f5;
  transform: translateX(-54px) translateY(8px) rotate(-11deg);
  z-index: 1;
}
.fan-center {
  background: linear-gradient(155deg, #ec4899, #f472b6);
  color: #ffffff;
  width: 122px;
  height: 136px;
  transform: translateY(-2px) rotate(0deg);
  z-index: 3;
}
.fan-right {
  background: var(--bg-surface);
  color: var(--text-primary);
  border: 1px solid var(--border-color);
  transform: translateX(54px) translateY(8px) rotate(11deg);
  z-index: 2;
}

.stack-fan-card:hover .fan-left {
  transform: translateX(-68px) translateY(4px) rotate(-15deg);
}
.stack-fan-card:hover .fan-center {
  transform: translateY(-8px) scale(1.04);
}
.stack-fan-card:hover .fan-right {
  transform: translateX(68px) translateY(4px) rotate(15deg);
}

.fan-kicker {
  font-family: var(--font-mono);
  font-size: 0.62rem;
  font-weight: 700;
  opacity: 0.8;
  letter-spacing: 0.05em;
}
.fan-main {
  font-family: var(--font-display);
  font-size: 0.98rem;
  line-height: 1.15;
}
.fan-sub-badge {
  font-size: 0.66rem;
  font-weight: 600;
  background: rgba(255, 255, 255, 0.22);
  padding: 2px 6px;
  border-radius: 6px;
  width: fit-content;
}

.stack-fan-footer {
  text-align: center;
}
.stack-fan-title {
  font-size: 0.9rem;
  font-weight: 700;
  color: var(--text-primary);
}
.stack-fan-link {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  font-size: 0.76rem;
  font-weight: 600;
  color: var(--text-secondary);
  margin-top: 0.15rem;
  transition: color 0.2s ease;
}
.stack-fan-link:hover {
  color: var(--accent);
}
.orange-play-icon {
  color: var(--accent);
  font-size: 0.7rem;
}

/* CARD 3: CERTIFICATE SPOTLIGHT */
.cert-spotlight-card {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  overflow: hidden;
  padding-bottom: 0;
}

.mini-pager {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
}
.mini-pager-btn {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background: var(--bg-surface);
  border: 1px solid var(--border-color);
  color: var(--text-primary);
  font-size: 0.72rem;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  transition: border-color 0.2s ease, transform 0.15s ease;
}
.mini-pager-btn:hover {
  border-color: var(--accent);
  transform: scale(1.06);
}
.mini-pager-count {
  font-family: var(--font-mono);
  font-size: 0.72rem;
  color: var(--text-muted);
}

.cert-spotlight-body {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  flex: 1;
  gap: 1rem;
}

.cert-spot-title {
  font-family: var(--font-display);
  font-size: 1.05rem;
  font-weight: 700;
  line-height: 1.25;
  color: var(--text-primary);
}
.cert-spot-issuer {
  font-size: 0.78rem;
  color: var(--text-muted);
  margin-top: 0.25rem;
}

.cert-book-preview {
  width: 82%;
  margin: 0 auto;
  height: 112px;
  border-radius: 14px 14px 0 0;
  background: var(--bg-surface);
  border: 1px solid var(--border-color);
  border-bottom: none;
  box-shadow: 0 -4px 20px rgba(0, 0, 0, 0.06);
  display: flex;
  overflow: hidden;
  text-align: left;
  transition: transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.cert-spotlight-card:hover .cert-book-preview {
  transform: translateY(-6px);
}

.cert-book-spine {
  width: 18px;
  background: var(--accent);
  flex-shrink: 0;
}

.cert-book-face {
  padding: 0.85rem 1rem;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  width: 100%;
}
.cert-book-year {
  font-family: var(--font-mono);
  font-size: 0.72rem;
  color: var(--text-muted);
}
.cert-book-cat {
  font-family: var(--font-display);
  font-size: 0.95rem;
  font-weight: 700;
  color: var(--text-primary);
}
.cert-book-cta {
  font-size: 0.76rem;
  font-weight: 600;
  color: var(--accent);
}

/* MID BENTO GRID (Location Map + Interactive Workflow) */
.bento-mid-grid {
  display: grid;
  grid-template-columns: 0.95fr 1.95fr;
  gap: 1.15rem;
}

.map-card {
  position: relative;
  padding: 0;
  overflow: hidden;
  min-height: 290px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.floating-map-tag {
  position: relative;
  z-index: 2;
  margin: 1.25rem 0 0 1.25rem;
}

.stylized-map {
  position: absolute;
  inset: 0;
  color: var(--text-primary);
  display: flex;
  align-items: center;
  justify-content: center;
}

.map-svg {
  width: 100%;
  height: 100%;
}

.map-pin-cluster {
  position: absolute;
  display: flex;
  align-items: center;
  justify-content: center;
}

.map-radar-ring {
  position: absolute;
  width: 44px;
  height: 44px;
  border-radius: 50%;
  background: var(--accent-soft);
  animation: radar-ping 2.2s cubic-bezier(0, 0, 0.2, 1) infinite;
}

@keyframes radar-ping {
  0% {
    transform: scale(0.5);
    opacity: 0.9;
  }
  100% {
    transform: scale(1.8);
    opacity: 0;
  }
}

.map-pin-core {
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: var(--accent);
  border: 3px solid var(--bg-surface);
  box-shadow: 0 4px 12px var(--accent-glow);
  position: relative;
  z-index: 2;
}

.map-caption-bar {
  position: relative;
  z-index: 2;
  margin: 0 1rem 1rem;
  padding: 0.7rem 0.95rem;
  border-radius: var(--radius-md);
  background: color-mix(in srgb, var(--bg-surface) 92%, transparent);
  backdrop-filter: blur(8px);
  border: 1px solid var(--border-color);
  display: flex;
  flex-direction: column;
  gap: 0.1rem;
}
.map-caption-bar strong {
  font-size: 0.86rem;
  color: var(--text-primary);
}
.map-caption-bar span {
  font-size: 0.74rem;
  color: var(--text-muted);
}

/* HOW WORK / N8N BENTO CARD */
.how-work-card {
  display: flex;
  flex-direction: column;
  gap: 0.9rem;
}

.sim-pill-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  padding: 0.35rem 0.85rem;
  border-radius: var(--radius-pill);
  border: 1px solid var(--border-color);
  background: var(--bg-surface);
  color: var(--text-primary);
  font-size: 0.76rem;
  font-weight: 600;
  transition: border-color 0.2s ease, color 0.2s ease;
}
.sim-pill-btn:hover,
.sim-pill-btn.playing {
  border-color: var(--accent);
  color: var(--accent);
}

.sim-live-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: var(--accent);
  animation: live-pulse 1.4s infinite;
}

@keyframes live-pulse {
  0% {
    box-shadow: 0 0 0 0 var(--accent-glow);
  }
  70% {
    box-shadow: 0 0 0 7px transparent;
  }
  100% {
    box-shadow: 0 0 0 0 transparent;
  }
}

.wf-progress-rail {
  height: 3px;
  border-radius: 3px;
  background: var(--bg-subtle);
  overflow: hidden;
}
.wf-progress-bar {
  height: 100%;
  background: var(--accent);
  transition: width 0.38s cubic-bezier(0.22, 1, 0.36, 1);
}

.wf-step-pills {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 0.5rem;
}

.wf-step-pill {
  padding: 0.52rem 0.65rem;
  border-radius: var(--radius-sm);
  border: 1px solid var(--border-color);
  background: var(--bg-surface);
  color: var(--text-secondary);
  font-size: 0.78rem;
  font-weight: 600;
  display: flex;
  align-items: center;
  gap: 0.4rem;
  transition: all 0.2s ease;
}
.wf-step-pill:hover {
  color: var(--text-primary);
  border-color: var(--border-strong);
}
.wf-step-pill.active {
  background: var(--btn-dark);
  color: var(--btn-dark-ink);
  border-color: var(--btn-dark);
}

.wf-step-num {
  font-family: var(--font-mono);
  font-size: 0.7rem;
  opacity: 0.75;
}

.wf-stage-body {
  display: flex;
  flex-direction: column;
  gap: 0.85rem;
}

.wf-stage-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  gap: 1rem;
  flex-wrap: wrap;
}
.wf-node-badge {
  font-family: var(--font-mono);
  font-size: 0.7rem;
  color: var(--accent);
  font-weight: 600;
}
.wf-stage-title {
  font-family: var(--font-display);
  font-size: 1.08rem;
  font-weight: 700;
  color: var(--text-primary);
}
.wf-stage-impact {
  font-size: 0.8rem;
  color: var(--text-secondary);
}

.wf-io-pair {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.75rem;
}
.wf-code-card {
  background: var(--bg-code);
  border-radius: var(--radius-md);
  overflow: hidden;
}
.wf-code-head {
  padding: 0.4rem 0.75rem;
  font-family: var(--font-mono);
  font-size: 0.68rem;
  color: #a1a1aa;
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
}
.wf-code-pre {
  padding: 0.75rem;
  font-family: var(--font-mono);
  font-size: 0.72rem;
  line-height: 1.48;
  color: var(--text-code);
  overflow-x: auto;
}

.panel-slide-enter-active,
.panel-slide-leave-active {
  transition: opacity 0.22s ease, transform 0.22s cubic-bezier(0.22, 1, 0.36, 1);
}
.panel-slide-enter-from {
  opacity: 0;
  transform: translateX(12px);
}
.panel-slide-leave-to {
  opacity: 0;
  transform: translateX(-12px);
}

/* SECTION WRAPPER */
.bento-section {
  margin-top: 4rem;
}

.section-toolbar {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  gap: 1.25rem;
  flex-wrap: wrap;
  margin-bottom: 1.5rem;
}

.section-tag {
  margin-bottom: 0.65rem;
}

.section-heading {
  font-family: var(--font-display);
  font-size: clamp(1.55rem, 2.8vw, 2.05rem);
  font-weight: 700;
  letter-spacing: -0.03em;
  color: var(--text-primary);
  line-height: 1.18;
}

.bento-sub-heading {
  font-family: var(--font-display);
  font-size: 1.18rem;
  font-weight: 700;
  color: var(--text-primary);
  margin-top: 0.6rem;
}

.section-copy {
  font-size: 0.92rem;
  color: var(--text-secondary);
  margin-top: 0.35rem;
}

.underline-link {
  color: var(--accent);
  text-decoration: underline;
  text-underline-offset: 4px;
}

.toolbar-controls {
  display: flex;
  align-items: center;
  gap: 0.65rem;
  flex-wrap: wrap;
}

.filter-capsule {
  display: inline-flex;
  padding: 3px;
  border-radius: var(--radius-pill);
  background: var(--bg-card);
  border: 1px solid var(--border-color);
  gap: 2px;
}

.capsule-btn {
  padding: 0.38rem 0.85rem;
  border-radius: var(--radius-pill);
  font-size: 0.78rem;
  font-weight: 600;
  color: var(--text-secondary);
  white-space: nowrap;
  transition: all 0.2s ease;
}
.capsule-btn:hover {
  color: var(--text-primary);
}
.capsule-btn.active {
  background: var(--btn-dark);
  color: var(--btn-dark-ink);
}

.pill-search {
  padding: 0.46rem 0.95rem;
  border-radius: var(--radius-pill);
  border: 1px solid var(--border-color);
  background: var(--bg-surface);
  color: var(--text-primary);
  font-family: inherit;
  font-size: 0.82rem;
  width: 195px;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}
.pill-search:focus {
  outline: none;
  border-color: var(--accent);
  box-shadow: 0 0 0 3px var(--accent-soft);
}

/* CURATED PROJECTS GRID */
.projects-bento-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.15rem;
}

.project-bento-card {
  background: var(--bg-surface);
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
}
.project-bento-card:hover {
  transform: translateY(-4px);
}

.project-card-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.mini-tag {
  background: var(--bg-card);
}
.project-year {
  font-family: var(--font-mono);
  font-size: 0.74rem;
  color: var(--text-muted);
}

.project-name {
  font-family: var(--font-display);
  font-size: 1.12rem;
  font-weight: 700;
  color: var(--text-primary);
  margin-top: 0.2rem;
}

.project-summary {
  font-size: 0.87rem;
  color: var(--text-secondary);
  line-height: 1.52;
  flex: 1;
}

.project-card-bottom {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-top: 0.85rem;
  margin-top: 0.35rem;
  border-top: 1px solid var(--border-subtle);
}

.project-slug {
  font-family: var(--font-mono);
  font-size: 0.74rem;
  color: var(--text-muted);
}

.project-gh-pill {
  display: inline-flex;
  align-items: center;
  gap: 0.25rem;
  padding: 0.32rem 0.75rem;
  border-radius: var(--radius-pill);
  background: var(--bg-card);
  font-size: 0.78rem;
  font-weight: 600;
  color: var(--text-primary);
  transition: background-color 0.2s ease, color 0.2s ease;
}
.project-gh-pill:hover {
  background: var(--btn-dark);
  color: var(--btn-dark-ink);
}
.arrow-hop {
  display: inline-block;
  transition: transform 0.2s ease;
}
.project-gh-pill:hover .arrow-hop {
  transform: translate(2px, -2px);
}

/* LIST TRANSITIONS */
.card-list-enter-active {
  transition: opacity 0.35s ease, transform 0.35s cubic-bezier(0.22, 1, 0.36, 1);
  transition-delay: var(--stagger, 0ms);
}
.card-list-leave-active {
  transition: opacity 0.18s ease, transform 0.18s ease;
}
.card-list-enter-from,
.card-list-leave-to {
  opacity: 0;
  transform: translateY(10px) scale(0.98);
}

/* SKILLS & ALL CERTIFICATES */
.skills-certs-split {
  display: grid;
  grid-template-columns: 1.25fr 0.95fr;
  gap: 1.15rem;
  align-items: start;
}

.skills-pill-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 0.75rem;
}

.skill-inner-card {
  background: var(--bg-surface);
  border: 1px solid var(--border-subtle);
  border-radius: var(--radius-md);
  padding: 0.9rem 1rem;
  transition: transform 0.22s ease, border-color 0.22s ease;
}
.skill-inner-card:hover {
  transform: translateY(-2px);
  border-color: var(--border-strong);
}

.skill-inner-top {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  gap: 0.5rem;
  margin-bottom: 0.25rem;
}
.skill-inner-top strong {
  font-size: 0.88rem;
  color: var(--text-primary);
}
.skill-inner-top span {
  font-family: var(--font-mono);
  font-size: 0.68rem;
  color: var(--accent);
}
.skill-inner-card p {
  font-size: 0.78rem;
  color: var(--text-secondary);
  line-height: 1.42;
}

.certs-mini-stack {
  display: flex;
  flex-direction: column;
  gap: 0.7rem;
}

.cert-list-tile {
  width: 100%;
  text-align: left;
  background: var(--bg-surface);
  border: 1px solid var(--border-subtle);
  border-radius: var(--radius-md);
  padding: 0.95rem 1.05rem;
  transition: transform 0.22s ease, border-color 0.22s ease, box-shadow 0.22s ease;
}
.cert-list-tile:hover {
  transform: translateY(-2px);
  border-color: var(--accent);
  box-shadow: var(--shadow-xs);
}

.cert-tile-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 0.3rem;
}
.cert-tile-issuer {
  font-size: 0.72rem;
  color: var(--text-muted);
}
.cert-tile-status {
  font-size: 0.7rem;
  font-weight: 700;
}
.status-pending {
  color: var(--status-warn);
}
.status-verified,
.status-digital {
  color: var(--status-ok);
}

.cert-tile-title {
  font-family: var(--font-display);
  font-size: 0.94rem;
  font-weight: 700;
  color: var(--text-primary);
  margin-bottom: 0.4rem;
}
.cert-tile-foot {
  display: flex;
  justify-content: space-between;
  font-size: 0.75rem;
  color: var(--text-secondary);
}
.cert-tile-cue {
  color: var(--accent);
  font-weight: 600;
}

/* CONTACT CARD */
.contact-bento-card {
  padding: 1.75rem;
}

.contact-bento-grid {
  display: grid;
  grid-template-columns: 0.9fr 1.2fr;
  gap: 2.25rem;
  align-items: start;
}

.contact-intro-col .section-heading {
  margin-top: 0.75rem;
}

.contact-quick-list {
  margin-top: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.quick-channel {
  background: var(--bg-surface);
  border: 1px solid var(--border-subtle);
  border-radius: var(--radius-md);
  padding: 0.85rem 1rem;
}

.qc-label {
  display: block;
  font-size: 0.72rem;
  font-weight: 600;
  color: var(--text-muted);
  margin-bottom: 0.2rem;
}
.qc-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
  flex-wrap: wrap;
}
.qc-row strong {
  font-size: 0.88rem;
  color: var(--text-primary);
}
.qc-link {
  font-size: 0.88rem;
  font-weight: 600;
  color: var(--accent);
}

.mini-copy-pill {
  padding: 0.25rem 0.65rem;
  border-radius: var(--radius-pill);
  background: var(--bg-card);
  font-size: 0.74rem;
  font-weight: 600;
  color: var(--text-primary);
  transition: all 0.2s ease;
}
.mini-copy-pill.copied {
  background: var(--btn-dark);
  color: var(--btn-dark-ink);
}

.contact-form-inner {
  background: var(--bg-surface);
  border: 1px solid var(--border-subtle);
  border-radius: var(--radius-md);
  padding: 1.35rem;
  display: flex;
  flex-direction: column;
  gap: 0.9rem;
}

.form-row-2 {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.85rem;
}
.form-row-3 {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 0.85rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}
.form-group label {
  font-size: 0.78rem;
  font-weight: 600;
  color: var(--text-secondary);
}

.form-control {
  width: 100%;
  padding: 0.6rem 0.85rem;
  border-radius: var(--radius-sm);
  border: 1px solid var(--border-color);
  background: var(--bg-input);
  color: var(--text-primary);
  font-family: inherit;
  font-size: 0.88rem;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}
.form-control:focus {
  outline: none;
  border-color: var(--accent);
  box-shadow: 0 0 0 3px var(--accent-soft);
}

.feedback-alert {
  padding: 0.7rem 0.9rem;
  border-radius: var(--radius-sm);
  font-size: 0.82rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.75rem;
  flex-wrap: wrap;
}
.feedback-alert.success {
  background: var(--status-ok-soft);
  color: var(--status-ok);
}
.feedback-alert.error {
  background: var(--danger-soft);
  color: var(--danger);
}
.alert-link {
  font-weight: 700;
  text-decoration: underline;
}

/* STATE / EMPTY */
.bento-state {
  background: var(--bg-card);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-lg);
  padding: 2.5rem;
  text-align: center;
  color: var(--text-secondary);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.85rem;
}

.empty-inline {
  display: flex;
  flex-direction: column;
  gap: 0.6rem;
  font-size: 0.84rem;
  color: var(--text-muted);
  padding: 1rem 0;
}

.inline-text-action {
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--accent);
  width: fit-content;
}
.inline-text-action:hover {
  text-decoration: underline;
}
.danger-text {
  color: var(--danger);
}

.spinner {
  width: 24px;
  height: 24px;
  border: 2.5px solid var(--border-color);
  border-top-color: var(--accent);
  border-radius: 50%;
  animation: spin 0.75s linear infinite;
}
@keyframes spin {
  to { transform: rotate(360deg); }
}

/* FOOTER */
.site-footer {
  border-top: 1px solid var(--border-color);
  padding: 1.5rem;
  font-size: 0.82rem;
  color: var(--text-muted);
}

.footer-inner {
  max-width: 1000px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  flex-wrap: wrap;
}

.footer-links {
  display: flex;
  align-items: center;
  gap: 1.25rem;
}
.footer-links a:hover {
  color: var(--text-primary);
}

/* MODALS */
.modal-enter-active,
.modal-leave-active {
  transition: opacity 0.22s ease;
}
.modal-enter-active .modal-box,
.modal-leave-active .modal-box {
  transition: transform 0.24s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.22s ease;
}
.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}
.modal-enter-from .modal-box,
.modal-leave-to .modal-box {
  opacity: 0;
  transform: scale(0.95) translateY(10px);
}

.fade-slide-enter-active,
.fade-slide-leave-active {
  transition: opacity 0.2s ease, transform 0.2s ease;
}
.fade-slide-enter-from,
.fade-slide-leave-to {
  opacity: 0;
  transform: translateY(-5px);
}

.modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(12, 12, 14, 0.55);
  backdrop-filter: blur(5px);
  z-index: 1000;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1.25rem;
}

.modal-box {
  background: var(--bg-surface);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-lg);
  width: 100%;
  max-width: 520px;
  max-height: 90vh;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  box-shadow: var(--shadow-lg);
}
.admin-modal-box {
  max-width: 720px;
}
.pin-modal-box {
  max-width: 380px;
}

.modal-header {
  padding: 1.25rem 1.5rem;
  border-bottom: 1px solid var(--border-color);
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 1rem;
}

.modal-kicker {
  font-family: var(--font-mono);
  font-size: 0.72rem;
  color: var(--accent);
  margin-bottom: 0.2rem;
}

.modal-title {
  font-family: var(--font-display);
  font-size: 1.2rem;
  font-weight: 700;
  color: var(--text-primary);
}

.modal-close {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  color: var(--text-muted);
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
.modal-close:hover {
  background: var(--bg-card);
  color: var(--text-primary);
}

.modal-body {
  padding: 1.5rem;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.modal-kv-list {
  border-top: 1px solid var(--border-color);
}
.modal-kv {
  display: flex;
  justify-content: space-between;
  padding: 0.65rem 0;
  border-bottom: 1px solid var(--border-color);
  font-size: 0.86rem;
}
.modal-kv span {
  color: var(--text-muted);
}

.modal-desc {
  font-size: 0.9rem;
  color: var(--text-primary);
  line-height: 1.6;
}
.modal-note {
  font-size: 0.82rem;
  color: var(--text-secondary);
}

.modal-footer {
  padding: 1rem 1.5rem;
  border-top: 1px solid var(--border-color);
  background: var(--bg-card);
  display: flex;
  justify-content: flex-end;
  gap: 0.75rem;
}
.modal-footer.between {
  justify-content: space-between;
  align-items: center;
}

/* ADMIN EXTRAS */
.admin-tab-strip {
  display: flex;
  border-bottom: 1px solid var(--border-color);
  background: var(--bg-card);
  padding: 0 1.5rem;
  gap: 1.5rem;
}
.admin-tab-btn {
  padding: 0.8rem 0;
  font-size: 0.84rem;
  font-weight: 600;
  color: var(--text-secondary);
  border-bottom: 2px solid transparent;
}
.admin-tab-btn.active {
  color: var(--accent);
  border-bottom-color: var(--accent);
}

.admin-bar-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  flex-wrap: wrap;
}
.admin-hint {
  font-size: 0.84rem;
  color: var(--text-secondary);
  max-width: 48ch;
}

.repo-curation-list {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}
.curation-row {
  display: flex;
  align-items: flex-start;
  gap: 0.75rem;
  padding: 0.75rem 0.9rem;
  border: 1px solid var(--border-color);
  border-radius: var(--radius-sm);
  cursor: pointer;
  background: var(--bg-page);
}
.curation-row.selected {
  border-color: var(--accent);
  background: var(--accent-soft);
}
.curation-row input {
  margin-top: 0.25rem;
  accent-color: var(--accent);
}
.curation-name {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.88rem;
}
.curation-lang {
  font-family: var(--font-mono);
  font-size: 0.7rem;
  color: var(--text-muted);
}
.curation-desc {
  font-size: 0.78rem;
  color: var(--text-secondary);
  margin-top: 0.15rem;
}

.admin-cert-form {
  background: var(--bg-card);
  border: 1px solid var(--border-color);
  border-radius: var(--radius-md);
  padding: 1.15rem;
  display: flex;
  flex-direction: column;
  gap: 0.85rem;
}
.admin-subhead {
  font-size: 0.9rem;
  font-weight: 700;
  color: var(--text-primary);
}
.admin-cert-list {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  margin-top: 0.65rem;
}
.admin-cert-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  padding: 0.75rem 0.9rem;
  border: 1px solid var(--border-color);
  border-radius: var(--radius-sm);
}
.admin-cert-meta {
  font-size: 0.76rem;
  color: var(--text-muted);
}
.btn-delete {
  color: var(--danger);
  font-size: 0.78rem;
  font-weight: 600;
}
.pin-actions {
  display: flex;
  justify-content: flex-end;
  gap: 0.65rem;
}

/* RESPONSIVE */
@media (max-width: 920px) {
  .bento-top-grid,
  .bento-mid-grid,
  .skills-certs-split,
  .contact-bento-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 680px) {
  .page-container {
    padding: 1rem 1rem 4rem;
  }

  .hero-section {
    padding: 1.25rem 0 2.5rem;
  }

  .projects-bento-grid,
  .skills-pill-grid,
  .wf-io-pair,
  .form-row-2,
  .form-row-3 {
    grid-template-columns: 1fr;
  }

  .wf-step-pills {
    grid-template-columns: repeat(2, 1fr);
  }

  .pill-search {
    width: 100%;
  }

  .header-email-link {
    font-size: 0.8rem;
  }
}
</style>
