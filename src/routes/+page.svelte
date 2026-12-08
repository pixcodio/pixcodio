<script lang="ts">
	import pixcodioLogo from '#lib/assets/logo/Logo Text Pixcodio Blue.png';

	const instagramUrl = 'https://www.instagram.com/pixcodio/';
</script>

<svelte:head>
	<title>Pixcodio — Ide Besar, Pengalaman Digital</title>
	<meta
		name="description"
		content="Pixcodio membantu bisnis bertumbuh lewat website, identitas brand, dan pengalaman digital yang dirancang dengan penuh perhatian."
	/>
	<meta name="theme-color" content="#f8faff" />
</svelte:head>

<div class="page-shell">
	<header class="site-header">
		<a class="brand" href="#beranda" aria-label="Pixcodio, kembali ke beranda">
			<img class="brand-logo" src={pixcodioLogo} alt="" />
		</a>

		<nav aria-label="Navigasi utama">
			<a href="#layanan">Layanan</a>
			<a href="#tentang">Tentang</a>
			<a href="#proses">Proses</a>
		</nav>

		<a class="header-cta" href={instagramUrl} target="_blank" rel="noreferrer">
			Mulai diskusi <span aria-hidden="true">↗</span>
		</a>
	</header>

	<main>
		<section class="hero section-wrap" id="beranda">
			<div class="hero-copy">
				<div class="eyebrow"><span class="eyebrow-dot"></span> Studio kreatif digital</div>
				<h1>
					Ide besar,<br />
					<span>pengalaman digital</span><br />
					yang berarti.
				</h1>
				<p class="hero-description">
					Kami merancang website dan identitas digital yang membantu bisnis tampil lebih percaya
					diri, terhubung dengan audiens, dan siap berkembang.
				</p>
				<div class="hero-actions">
					<a class="button button-primary" href={instagramUrl} target="_blank" rel="noreferrer">
						Ceritakan ide Anda <span aria-hidden="true">↗</span>
					</a>
					<a class="text-link" href="#layanan">
						Jelajahi layanan <span aria-hidden="true">↓</span>
					</a>
				</div>
				<div class="hero-note">
					<span class="note-line"></span>
					<p>Dirancang dengan tujuan. Dibangun untuk bertumbuh.</p>
				</div>
			</div>

			<div class="hero-art" aria-label="Ilustrasi antarmuka website Pixcodio" role="img">
				<div class="art-orbit orbit-one"></div>
				<div class="art-orbit orbit-two"></div>
				<div class="art-glow"></div>
				<div class="floating-label label-top"><span></span> Desain yang terasa tepat</div>
				<div class="browser-card">
					<div class="browser-top">
						<div class="browser-dots"><i></i><i></i><i></i></div>
						<div class="browser-address"></div>
						<div class="browser-menu"><i></i><i></i></div>
					</div>
					<div class="browser-content">
						<div class="mock-nav">
							<div class="mock-logo"></div>
							<div class="mock-links"><i></i><i></i><i></i></div>
							<div class="mock-nav-button"></div>
						</div>
						<div class="mock-hero">
							<div class="mock-copy">
								<div class="mock-kicker"></div>
								<div class="mock-title"></div>
								<div class="mock-title mock-title-short"></div>
								<div class="mock-subtitle"></div>
								<div class="mock-subtitle mock-subtitle-short"></div>
								<div class="mock-button"></div>
							</div>
							<div class="mock-shape">
								<div class="shape-back"></div>
								<div class="shape-front"><span></span></div>
								<div class="shape-glass"></div>
								<div class="shape-stem"></div>
								<div class="shape-base"></div>
							</div>
						</div>
						<div class="mock-bottom">
							<div class="mock-bottom-line"></div>
							<div class="mock-bottom-line short"></div>
							<div class="mock-bottom-line shorter"></div>
						</div>
					</div>
				</div>
				<div class="floating-label label-bottom">
					<svg class="label-spark" viewBox="0 0 24 24" fill="none" aria-hidden="true">
						<path
							d="M12 2.5 14.6 9.4 21.5 12l-6.9 2.6L12 21.5l-2.6-6.9L2.5 12l6.9-2.6L12 2.5Z"
							stroke="currentColor"
							stroke-linejoin="round"
						/>
					</svg>
					<span><strong>Detail yang bermakna</strong><small>di setiap interaksi</small></span>
				</div>
				<div class="art-index">01 <span>/</span> 03</div>
			</div>
		</section>

		<section class="intro-strip" id="tentang">
			<div class="section-wrap intro-inner">
				<p class="intro-label">Ruang untuk ide yang lebih baik</p>
				<p class="intro-copy">
					Pixcodio adalah partner kreatif untuk bisnis yang ingin <strong>tampil jelas</strong>,
					<strong>terasa berbeda</strong>, dan punya fondasi digital yang kuat.
				</p>
				<div class="intro-mark" aria-hidden="true">
					<svg viewBox="0 0 48 48" fill="none">
						<path d="M8 34 22 10l8 14 5-8 9 18H8Z" stroke="currentColor" stroke-width="1.5" />
						<circle cx="34" cy="12" r="3" fill="currentColor" />
					</svg>
				</div>
			</div>
		</section>

		<section class="services section-wrap" id="layanan">
			<div class="section-heading">
				<div>
					<p class="section-kicker">Apa yang kami kerjakan</p>
					<h2>Fondasi digital untuk<br />langkah Anda berikutnya.</h2>
				</div>
				<p class="heading-aside">
					Dari kesan pertama hingga pengalaman sehari-hari, setiap bagian dibuat agar bekerja dengan
					baik dan terasa konsisten.
				</p>
			</div>

			<div class="service-grid">
				<article class="service-card">
					<div class="service-topline"><span>01</span><span class="service-arrow">↗</span></div>
					<div class="service-icon icon-web" aria-hidden="true">
						<span></span><i></i><i></i>
					</div>
					<h3>Website &amp; pengalaman digital</h3>
					<p>
						Website yang cepat, responsif, dan mudah digunakan—dibangun untuk menyampaikan nilai
						brand dengan jelas.
					</p>
					<div class="service-tags"><span>Web design</span><span>Development</span></div>
				</article>
				<article class="service-card">
					<div class="service-topline"><span>02</span><span class="service-arrow">↗</span></div>
					<div class="service-icon icon-brand" aria-hidden="true">
						<span class="brand-ring"></span><span class="brand-core"></span>
					</div>
					<h3>Identitas &amp; strategi brand</h3>
					<p>
						Karakter visual dan arah brand yang konsisten, mudah dikenali, dan terasa autentik bagi
						audiens Anda.
					</p>
					<div class="service-tags"><span>Brand identity</span><span>Art direction</span></div>
				</article>
				<article class="service-card">
					<div class="service-topline"><span>03</span><span class="service-arrow">↗</span></div>
					<div class="service-icon icon-growth" aria-hidden="true">
						<span></span><span></span><span></span>
						<i></i>
					</div>
					<h3>Konten &amp; pertumbuhan digital</h3>
					<p>
						Konten dan aset digital yang mendukung komunikasi brand serta membangun hubungan jangka
						panjang.
					</p>
					<div class="service-tags"><span>Digital content</span><span>Social media</span></div>
				</article>
			</div>
		</section>

		<section class="approach-section" id="proses">
			<div class="section-wrap approach-inner">
				<div class="approach-copy">
					<p class="section-kicker">Cara kami bekerja</p>
					<h2>Kolaborasi yang jelas.<br /><span>Hasil yang terarah.</span></h2>
					<p>
						Setiap proyek dimulai dengan memahami kebutuhan Anda. Lalu kami merancang solusi yang
						tepat, mengerjakannya bersama, dan menyempurnakan setiap detail sebelum diluncurkan.
					</p>
					<a class="text-link approach-link" href={instagramUrl} target="_blank" rel="noreferrer">
						Kenali kami lebih dekat <span aria-hidden="true">↗</span>
					</a>
				</div>
				<div class="process-list">
					<div class="process-item">
						<span class="process-number">01</span>
						<div>
							<h3>Dengarkan</h3>
							<p>Memahami tujuan, tantangan, dan audiens Anda.</p>
						</div>
						<span class="process-check">+</span>
					</div>
					<div class="process-item">
						<span class="process-number">02</span>
						<div>
							<h3>Rancang</h3>
							<p>Menentukan arah kreatif dan solusi yang paling relevan.</p>
						</div>
						<span class="process-check">+</span>
					</div>
					<div class="process-item">
						<span class="process-number">03</span>
						<div>
							<h3>Wujudkan</h3>
							<p>Membangun, menguji, dan memoles tiap detail bersama.</p>
						</div>
						<span class="process-check">+</span>
					</div>
					<div class="process-item">
						<span class="process-number">04</span>
						<div>
							<h3>Bertumbuh</h3>
							<p>Meluncurkan fondasi yang siap berkembang bersama bisnis Anda.</p>
						</div>
						<span class="process-check">↗</span>
					</div>
				</div>
			</div>
		</section>

		<section class="contact-section section-wrap">
			<div class="contact-card">
				<div class="contact-orb orb-a"></div>
				<div class="contact-orb orb-b"></div>
				<div class="contact-content">
					<p class="contact-kicker">Punya sesuatu yang ingin diwujudkan?</p>
					<h2>Mari buat hal<br />yang berarti.</h2>
					<p class="contact-description">
						Ceritakan tujuan Anda. Kita mulai dari percakapan sederhana.
					</p>
					<a class="button button-light" href={instagramUrl} target="_blank" rel="noreferrer">
						Hubungi Pixcodio <span aria-hidden="true">↗</span>
					</a>
				</div>
				<div class="contact-decoration" aria-hidden="true">
					<div class="deco-ring ring-outer"></div>
					<div class="deco-ring ring-middle"></div>
					<div class="deco-ring ring-inner"></div>
					<div class="deco-center"></div>
				</div>
				<div class="contact-signature">PIXCODIO® <span>— EST. WITH INTENTION</span></div>
			</div>
		</section>
	</main>

	<footer class="site-footer section-wrap">
		<a class="brand footer-brand" href="#beranda" aria-label="Pixcodio, kembali ke beranda">
			<img class="brand-logo" src={pixcodioLogo} alt="" />
		</a>
		<p>Ide yang baik layak mendapat pengalaman yang baik.</p>
		<a class="instagram-link" href={instagramUrl} target="_blank" rel="noreferrer">
			Instagram <span aria-hidden="true">↗</span>
		</a>
		<span class="copyright">© 2026 Pixcodio</span>
	</footer>
</div>

<style>
	:global(*) {
		box-sizing: border-box;
	}

	:global(html) {
		scroll-behavior: smooth;
		scroll-padding-top: 90px;
	}

	:global(body) {
		margin: 0;
		background: #f8faff;
		color: #102247;
		font-family: 'inter', 'Avenir Next', Avenir, 'Segoe UI', sans-serif;
		-webkit-font-smoothing: antialiased;
	}

	:global(a) {
		color: inherit;
		text-decoration: none;
	}

	:global(::selection) {
		background: #b7dfff;
		color: #014afe;
	}

	.page-shell {
		overflow: hidden;
	}

	.section-wrap,
	.site-header {
		width: min(1160px, calc(100% - 96px));
		margin-inline: auto;
	}

	.site-header {
		height: 92px;
		display: flex;
		align-items: center;
		justify-content: space-between;
		border-bottom: 1px solid #e8edf7;
	}

	.brand {
		display: inline-flex;
		align-items: center;
		flex-shrink: 0;
	}

	.brand-logo {
		display: block;
		width: 158px;
		height: auto;
	}

	.site-header nav {
		display: flex;
		gap: 38px;
		margin-left: 112px;
		color: #64728d;
		font-size: 13px;
		font-weight: 550;
	}

	.site-header nav a,
	.instagram-link {
		transition: color 160ms ease;
	}

	.site-header nav a:hover,
	.instagram-link:hover {
		color: #014afe;
	}

	.header-cta {
		display: inline-flex;
		align-items: center;
		gap: 18px;
		padding: 12px 17px;
		border: 1px solid #dfe6f3;
		border-radius: 7px;
		color: #014afe;
		font-size: 12px;
		font-weight: 650;
		transition:
			background 160ms ease,
			border-color 160ms ease,
			transform 160ms ease;
	}

	.header-cta:hover {
		transform: translateY(-1px);
		border-color: #b6c9fb;
		background: #fff;
	}

	.header-cta span,
	.button span,
	.text-link span {
		font-size: 16px;
	}

	.hero {
		min-height: 650px;
		display: grid;
		grid-template-columns: 1fr 1.03fr;
		align-items: center;
		gap: 38px;
		padding-top: 53px;
		padding-bottom: 62px;
	}

	.hero-copy {
		padding-top: 2px;
	}

	.eyebrow,
	.section-kicker {
		display: flex;
		align-items: center;
		gap: 9px;
		color: #014afe;
		font-size: 11px;
		font-weight: 700;
		letter-spacing: 0.11em;
		text-transform: uppercase;
	}

	.eyebrow-dot {
		width: 7px;
		height: 7px;
		border-radius: 50%;
		background: linear-gradient(135deg, #011efe, #01d3fe);
		box-shadow: 0 0 0 4px #e7efff;
	}

	h1,
	h2,
	h3,
	p {
		margin-top: 0;
	}

	.hero h1 {
		margin: 24px 0 20px;
		color: #102247;
		font-size: clamp(42px, 5vw, 65px);
		font-weight: 590;
		letter-spacing: -0.065em;
		line-height: 1.09;
	}

	.hero h1 span {
		color: #014afe;
	}

	.hero-description {
		max-width: 430px;
		margin-bottom: 27px;
		color: #66748f;
		font-size: 14px;
		line-height: 1.85;
	}

	.hero-actions {
		display: flex;
		align-items: center;
		gap: 25px;
	}

	.button {
		min-height: 48px;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		gap: 23px;
		padding: 0 19px;
		border-radius: 6px;
		font-size: 12px;
		font-weight: 650;
		transition:
			transform 160ms ease,
			box-shadow 160ms ease;
	}

	.button:hover {
		transform: translateY(-2px);
	}

	.button-primary {
		background: linear-gradient(105deg, #011efe, #0879ff);
		box-shadow: 0 8px 18px #014afe2b;
		color: #fff;
	}

	.button-primary:hover {
		box-shadow: 0 11px 22px #014afe3b;
	}

	.text-link {
		display: inline-flex;
		align-items: center;
		gap: 10px;
		color: #014afe;
		font-size: 12px;
		font-weight: 650;
	}

	.hero-note {
		display: flex;
		align-items: center;
		gap: 11px;
		margin-top: 54px;
	}

	.note-line {
		width: 25px;
		height: 1px;
		background: #a7b5cf;
	}

	.hero-note p {
		margin: 0;
		color: #8390a7;
		font-size: 10px;
		letter-spacing: 0.025em;
	}

	.hero-art {
		position: relative;
		min-width: 0;
		height: 510px;
		display: grid;
		place-items: center;
	}

	.art-glow {
		position: absolute;
		width: 380px;
		height: 380px;
		border-radius: 50%;
		background: radial-gradient(circle, #dceaff 0%, #e8f3ff 43%, #f8faff00 72%);
	}

	.art-orbit {
		position: absolute;
		border: 1px solid #dce6f6;
		border-radius: 50%;
		transform: rotate(-20deg);
	}

	.orbit-one {
		width: 530px;
		height: 250px;
	}

	.orbit-two {
		width: 420px;
		height: 350px;
		transform: rotate(38deg);
	}

	.browser-card {
		position: relative;
		z-index: 1;
		width: min(100%, 452px);
		overflow: hidden;
		border: 1px solid #e5ebf5;
		border-radius: 12px;
		background: #fff;
		box-shadow:
			0 38px 80px #36537c1c,
			0 8px 22px #36537c0c;
		transform: rotate(-2.2deg);
	}

	.browser-top {
		height: 40px;
		display: flex;
		align-items: center;
		gap: 16px;
		padding: 0 15px;
		border-bottom: 1px solid #edf1f7;
	}

	.browser-dots {
		display: flex;
		gap: 4px;
	}

	.browser-dots i {
		width: 5px;
		height: 5px;
		border-radius: 50%;
		background: #e2e8f2;
	}

	.browser-dots i:first-child {
		background: #a6c4ff;
	}

	.browser-address {
		width: 160px;
		height: 13px;
		margin-inline: auto;
		border-radius: 3px;
		background: #f4f6fa;
	}

	.browser-menu {
		display: grid;
		gap: 3px;
	}

	.browser-menu i {
		width: 10px;
		height: 1px;
		background: #c4cede;
	}

	.browser-content {
		padding: 0 25px 20px;
	}

	.mock-nav {
		height: 51px;
		display: flex;
		align-items: center;
		justify-content: space-between;
	}

	.mock-logo {
		width: 48px;
		height: 7px;
		border-radius: 4px;
		background: #12264c;
	}

	.mock-links {
		display: flex;
		gap: 12px;
		margin-left: auto;
		margin-right: 17px;
	}

	.mock-links i {
		width: 21px;
		height: 3px;
		border-radius: 3px;
		background: #dce3ee;
	}

	.mock-nav-button {
		width: 48px;
		height: 16px;
		border-radius: 3px;
		background: #084bff;
	}

	.mock-hero {
		min-height: 222px;
		display: grid;
		grid-template-columns: 1fr 0.9fr;
		align-items: center;
		overflow: hidden;
		padding: 9px 13px 10px;
		border-radius: 7px;
		background: #f2f6ff;
	}

	.mock-kicker {
		width: 42px;
		height: 4px;
		margin-bottom: 11px;
		border-radius: 3px;
		background: #39aafa;
	}

	.mock-title {
		width: 116px;
		height: 12px;
		margin-bottom: 5px;
		border-radius: 3px;
		background: #15305f;
	}

	.mock-title-short {
		width: 83px;
		margin-bottom: 9px;
	}

	.mock-subtitle {
		width: 125px;
		height: 3px;
		margin-bottom: 4px;
		border-radius: 2px;
		background: #bdc9dc;
	}

	.mock-subtitle-short {
		width: 87px;
		margin-bottom: 11px;
	}

	.mock-button {
		width: 54px;
		height: 17px;
		border-radius: 3px;
		background: #0748ff;
	}

	.mock-shape {
		position: relative;
		height: 180px;
	}

	.shape-back {
		position: absolute;
		top: 17px;
		right: 9px;
		width: 129px;
		height: 141px;
		border-radius: 50% 50% 43% 43%;
		background: linear-gradient(145deg, #d3f4ff, #a5c4ff);
		transform: rotate(-14deg);
	}

	.shape-front {
		position: absolute;
		top: 51px;
		right: 29px;
		z-index: 1;
		width: 89px;
		height: 90px;
		border-radius: 26px 26px 14px 14px;
		background: linear-gradient(150deg, #0d45ee, #07b5f6);
		box-shadow: 8px 12px 20px #4273df42;
		transform: rotate(12deg);
	}

	.shape-front span {
		position: absolute;
		top: 17px;
		left: 16px;
		width: 55px;
		height: 2px;
		border-radius: 2px;
		background: #ffffffa6;
	}

	.shape-glass {
		position: absolute;
		top: 32px;
		right: 56px;
		z-index: 2;
		width: 51px;
		height: 67px;
		border: 1px solid #fff9;
		border-radius: 6px;
		background: linear-gradient(145deg, #ffffffa3, #ffffff2b);
		transform: rotate(12deg);
		backdrop-filter: blur(2px);
	}

	.shape-stem {
		position: absolute;
		right: 67px;
		bottom: 11px;
		z-index: 0;
		width: 2px;
		height: 36px;
		background: #6490d8;
	}

	.shape-base {
		position: absolute;
		right: 45px;
		bottom: 8px;
		z-index: 1;
		width: 46px;
		height: 3px;
		border-radius: 50%;
		background: #5282cd;
	}

	.mock-bottom {
		display: flex;
		align-items: center;
		gap: 10px;
		padding-top: 16px;
	}

	.mock-bottom-line {
		width: 78px;
		height: 4px;
		border-radius: 4px;
		background: #dee5ef;
	}

	.mock-bottom-line.short {
		width: 55px;
	}

	.mock-bottom-line.shorter {
		width: 38px;
	}

	.floating-label {
		position: absolute;
		z-index: 2;
		display: flex;
		align-items: center;
		border: 1px solid #e9eef7;
		border-radius: 7px;
		background: #fff;
		box-shadow: 0 11px 32px #24436e16;
		color: #334361;
		font-size: 10px;
		font-weight: 600;
	}

	.label-top {
		top: 83px;
		left: -1px;
		gap: 8px;
		padding: 10px 12px;
	}

	.label-top > span {
		width: 7px;
		height: 7px;
		border-radius: 50%;
		background: #2ab78c;
		box-shadow: 0 0 0 3px #e4f8f0;
	}

	.label-bottom {
		right: 1px;
		bottom: 67px;
		gap: 10px;
		padding: 10px 14px;
	}

	.label-spark {
		width: 22px;
		height: 22px;
		color: #08aef7;
	}

	.label-bottom strong,
	.label-bottom small {
		display: block;
	}

	.label-bottom strong {
		font-size: 9px;
	}

	.label-bottom small {
		margin-top: 3px;
		color: #8a97ac;
		font-size: 8px;
		font-weight: 450;
	}

	.art-index {
		position: absolute;
		right: 17px;
		bottom: 17px;
		color: #52617b;
		font-size: 9px;
		font-weight: 650;
		letter-spacing: 0.08em;
	}

	.art-index span {
		margin-inline: 5px;
		color: #b3bfd1;
	}

	.intro-strip {
		border-block: 1px solid #e8edf7;
		background: #fff;
	}

	.intro-inner {
		min-height: 170px;
		display: grid;
		grid-template-columns: 0.75fr 1.6fr 80px;
		align-items: center;
		gap: 60px;
	}

	.intro-label {
		margin: 0;
		color: #8794aa;
		font-size: 10px;
		font-weight: 650;
		letter-spacing: 0.1em;
		text-transform: uppercase;
	}

	.intro-copy {
		max-width: 640px;
		margin: 0;
		color: #52617b;
		font-size: 17px;
		font-weight: 420;
		line-height: 1.7;
	}

	.intro-copy strong {
		color: #014afe;
		font-weight: 650;
	}

	.intro-mark {
		width: 48px;
		color: #01a9f6;
	}

	.services {
		padding-top: 118px;
		padding-bottom: 123px;
	}

	.section-heading {
		display: flex;
		align-items: flex-end;
		justify-content: space-between;
		gap: 40px;
		margin-bottom: 48px;
	}

	.section-kicker {
		margin-bottom: 18px;
		font-size: 10px;
	}

	.section-heading h2,
	.approach-copy h2 {
		margin: 0;
		color: #102247;
		font-size: clamp(32px, 4vw, 44px);
		font-weight: 570;
		letter-spacing: -0.055em;
		line-height: 1.15;
	}

	.heading-aside {
		max-width: 320px;
		margin: 0 0 3px;
		color: #78859b;
		font-size: 12px;
		line-height: 1.8;
	}

	.service-grid {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 16px;
	}

	.service-card {
		min-height: 310px;
		padding: 23px 24px 21px;
		border: 1px solid #e7ecf5;
		border-radius: 8px;
		background: #fff;
		transition:
			transform 180ms ease,
			box-shadow 180ms ease,
			border-color 180ms ease;
	}

	.service-card:hover {
		transform: translateY(-4px);
		border-color: #d4e0fa;
		box-shadow: 0 18px 45px #2946730c;
	}

	.service-topline {
		display: flex;
		align-items: center;
		justify-content: space-between;
		color: #9aa6ba;
		font-size: 10px;
		font-weight: 600;
	}

	.service-arrow {
		color: #014afe;
		font-size: 15px;
	}

	.service-icon {
		position: relative;
		width: 46px;
		height: 46px;
		margin: 28px 0 21px;
		border: 1px solid #dce8ff;
		border-radius: 12px;
		background: #f5f8ff;
	}

	.icon-web > span {
		position: absolute;
		inset: 10px 8px;
		border: 1.5px solid #1672ff;
		border-radius: 4px;
	}

	.icon-web > span::before {
		position: absolute;
		top: 5px;
		right: 0;
		left: 0;
		height: 1px;
		background: #1672ff;
		content: '';
	}

	.icon-web i {
		position: absolute;
		top: 13px;
		width: 2px;
		height: 2px;
		border-radius: 50%;
		background: #10b7f5;
	}

	.icon-web i:first-of-type {
		left: 11px;
	}

	.icon-web i:last-of-type {
		left: 15px;
	}

	.icon-brand .brand-ring {
		position: absolute;
		top: 10px;
		left: 10px;
		width: 23px;
		height: 23px;
		border: 1.5px solid #1684ff;
		border-radius: 50%;
	}

	.icon-brand .brand-core {
		position: absolute;
		top: 16px;
		left: 16px;
		width: 11px;
		height: 11px;
		border-radius: 50%;
		background: linear-gradient(135deg, #011efe, #01d3fe);
	}

	.icon-growth > span {
		position: absolute;
		bottom: 10px;
		width: 5px;
		border-radius: 2px 2px 0 0;
		background: #a9d8ff;
	}

	.icon-growth > span:nth-child(1) {
		left: 10px;
		height: 10px;
	}

	.icon-growth > span:nth-child(2) {
		left: 19px;
		height: 16px;
		background: #60b9fc;
	}

	.icon-growth > span:nth-child(3) {
		left: 28px;
		height: 22px;
		background: #1471ff;
	}

	.icon-growth i {
		position: absolute;
		top: 11px;
		right: 9px;
		width: 14px;
		height: 9px;
		border-top: 1.5px solid #01aaf4;
		border-right: 1.5px solid #01aaf4;
		transform: skew(-30deg) rotate(-35deg);
	}

	.service-card h3 {
		margin-bottom: 11px;
		color: #172a4c;
		font-size: 15px;
		font-weight: 650;
		letter-spacing: -0.025em;
	}

	.service-card > p {
		min-height: 63px;
		margin-bottom: 19px;
		color: #7a879d;
		font-size: 11px;
		line-height: 1.8;
	}

	.service-tags {
		display: flex;
		flex-wrap: wrap;
		gap: 6px;
	}

	.service-tags span {
		padding: 6px 8px;
		border-radius: 4px;
		background: #f2f6fd;
		color: #70809b;
		font-size: 8px;
		font-weight: 550;
	}

	.approach-section {
		background: #f0f5ff;
	}

	.approach-inner {
		min-height: 480px;
		display: grid;
		grid-template-columns: 0.9fr 1fr;
		align-items: center;
		gap: 105px;
		padding-block: 92px;
	}

	.approach-copy .section-kicker {
		margin-bottom: 18px;
	}

	.approach-copy h2 {
		font-size: clamp(32px, 4vw, 42px);
	}

	.approach-copy h2 span {
		color: #014afe;
	}

	.approach-copy > p:not(.section-kicker) {
		max-width: 420px;
		margin: 20px 0 22px;
		color: #72809a;
		font-size: 12px;
		line-height: 1.9;
	}

	.approach-link {
		padding-bottom: 5px;
		border-bottom: 1px solid #bdcfff;
	}

	.process-list {
		border-top: 1px solid #dbe5f5;
	}

	.process-item {
		min-height: 76px;
		display: grid;
		grid-template-columns: 42px 1fr 20px;
		align-items: center;
		gap: 11px;
		border-bottom: 1px solid #dbe5f5;
	}

	.process-number {
		align-self: start;
		padding-top: 23px;
		color: #3673ed;
		font-size: 9px;
		font-weight: 650;
	}

	.process-item h3 {
		margin: 0 0 5px;
		color: #172a4c;
		font-size: 13px;
		font-weight: 650;
	}

	.process-item p {
		margin: 0;
		color: #8491a8;
		font-size: 10px;
	}

	.process-check {
		color: #3e78ea;
		font-size: 14px;
		font-weight: 400;
	}

	.contact-section {
		padding-top: 106px;
		padding-bottom: 106px;
	}

	.contact-card {
		position: relative;
		min-height: 380px;
		overflow: hidden;
		border-radius: 10px;
		background: linear-gradient(111deg, #061fbb 0%, #0348ec 58%, #04a9ef 100%);
		color: #fff;
	}

	.contact-content {
		position: relative;
		z-index: 2;
		padding: 57px 64px 67px;
	}

	.contact-kicker {
		margin-bottom: 17px;
		color: #ffffffb8;
		font-size: 10px;
		font-weight: 600;
		letter-spacing: 0.12em;
		text-transform: uppercase;
	}

	.contact-content h2 {
		margin-bottom: 13px;
		font-size: clamp(36px, 4vw, 48px);
		font-weight: 550;
		letter-spacing: -0.055em;
		line-height: 1.1;
	}

	.contact-description {
		margin-bottom: 24px;
		color: #ffffffbd;
		font-size: 11px;
	}

	.button-light {
		min-height: 43px;
		background: #fff;
		color: #014afe;
	}

	.button-light:hover {
		box-shadow: 0 8px 20px #001c6e36;
	}

	.contact-orb {
		position: absolute;
		border: 1px solid #ffffff24;
		border-radius: 50%;
	}

	.orb-a {
		top: -245px;
		right: -25px;
		width: 680px;
		height: 680px;
	}

	.orb-b {
		top: -172px;
		right: 45px;
		width: 535px;
		height: 535px;
	}

	.contact-decoration {
		position: absolute;
		top: 50%;
		right: 11%;
		width: 270px;
		height: 270px;
		transform: translateY(-53%);
	}

	.deco-ring {
		position: absolute;
		top: 50%;
		left: 50%;
		border: 1px solid #ffffff31;
		border-radius: 50%;
		transform: translate(-50%, -50%);
	}

	.ring-outer {
		width: 260px;
		height: 260px;
	}

	.ring-middle {
		width: 195px;
		height: 195px;
	}

	.ring-inner {
		width: 128px;
		height: 128px;
		border-color: #ffffff54;
	}

	.deco-center {
		position: absolute;
		top: 50%;
		left: 50%;
		width: 53px;
		height: 53px;
		border: 1px solid #ffffffb8;
		border-radius: 17px;
		background: linear-gradient(145deg, #ffffff64, #ffffff15);
		transform: translate(-50%, -50%) rotate(45deg);
		box-shadow: 0 0 50px #ffffff38;
	}

	.contact-signature {
		position: absolute;
		right: 27px;
		bottom: 22px;
		color: #ffffffc7;
		font-size: 8px;
		font-weight: 650;
		letter-spacing: 0.15em;
	}

	.contact-signature span {
		color: #ffffff82;
		font-weight: 450;
	}

	.site-footer {
		min-height: 104px;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 22px;
		border-top: 1px solid #e6ecf5;
	}

	.footer-brand .brand-logo {
		width: 145px;
	}

	.site-footer > p {
		margin: 0;
		color: #8a97ac;
		font-size: 10px;
	}

	.instagram-link {
		display: inline-flex;
		align-items: center;
		gap: 7px;
		color: #52617b;
		font-size: 10px;
		font-weight: 600;
	}

	.instagram-link span {
		color: #014afe;
		font-size: 13px;
	}

	.copyright {
		color: #a0aabd;
		font-size: 9px;
	}

	@media (min-width: 1440px) {
		.hero {
			min-height: 700px;
		}
	}

	@media (max-width: 900px) {
		.section-wrap,
		.site-header {
			width: min(100% - 56px, 720px);
		}

		.site-header nav {
			gap: 20px;
			margin-left: 0;
		}

		.hero {
			min-height: 590px;
			grid-template-columns: 1fr 0.9fr;
			gap: 10px;
		}

		.hero h1 {
			font-size: clamp(39px, 6vw, 55px);
		}

		.hero-art {
			height: 420px;
		}

		.browser-card {
			width: 108%;
		}

		.label-top {
			left: -9px;
		}

		.intro-inner {
			grid-template-columns: 0.7fr 1.6fr 45px;
			gap: 25px;
		}

		.approach-inner {
			gap: 54px;
		}

		.contact-decoration {
			right: 5%;
			transform: translate(10%, -53%) scale(0.85);
		}
	}

	@media (max-width: 640px) {
		.section-wrap,
		.site-header {
			width: calc(100% - 40px);
		}

		.site-header {
			height: 74px;
		}

		.brand-logo {
			width: 139px;
		}

		.site-header nav {
			display: none;
		}

		.header-cta {
			gap: 10px;
			padding: 10px 12px;
			font-size: 10px;
		}

		.hero {
			grid-template-columns: 1fr;
			gap: 5px;
			padding-top: 63px;
			padding-bottom: 29px;
		}

		.eyebrow {
			font-size: 9px;
		}

		.hero h1 {
			margin-top: 21px;
			font-size: clamp(43px, 11vw, 59px);
		}

		.hero-description {
			max-width: 400px;
			font-size: 13px;
		}

		.hero-actions {
			gap: 17px;
		}

		.button {
			gap: 14px;
			padding-inline: 14px;
			font-size: 11px;
		}

		.text-link {
			gap: 6px;
			font-size: 10px;
		}

		.hero-note {
			margin-top: 28px;
		}

		.hero-art {
			height: 360px;
			margin-top: 3px;
		}

		.browser-card {
			width: min(100%, 420px);
		}

		.browser-content {
			padding-inline: 16px;
		}

		.mock-hero {
			min-height: 190px;
		}

		.mock-shape {
			transform: scale(0.85);
			transform-origin: center;
		}

		.label-top {
			top: 32px;
			left: -6px;
			padding: 8px 10px;
			font-size: 8px;
		}

		.label-bottom {
			right: -2px;
			bottom: 39px;
			padding: 8px 10px;
		}

		.orbit-one {
			width: 120%;
			height: 210px;
		}

		.orbit-two {
			width: 100%;
			height: 290px;
		}

		.art-index {
			right: 3px;
			bottom: 7px;
		}

		.intro-inner {
			min-height: 0;
			grid-template-columns: 1fr 34px;
			gap: 15px;
			padding-block: 30px;
		}

		.intro-label {
			grid-column: 1 / -1;
		}

		.intro-copy {
			font-size: 15px;
		}

		.intro-mark {
			width: 34px;
		}

		.services {
			padding-top: 79px;
			padding-bottom: 79px;
		}

		.section-heading {
			display: block;
			margin-bottom: 30px;
		}

		.section-heading h2,
		.approach-copy h2 {
			font-size: 34px;
		}

		.heading-aside {
			margin-top: 15px;
			font-size: 11px;
		}

		.service-grid {
			grid-template-columns: 1fr;
			gap: 11px;
		}

		.service-card {
			min-height: 0;
			padding: 19px;
		}

		.service-icon {
			margin: 21px 0 16px;
		}

		.service-card > p {
			min-height: 0;
			max-width: 370px;
		}

		.approach-inner {
			grid-template-columns: 1fr;
			gap: 38px;
			padding-block: 76px;
		}

		.approach-copy > p:not(.section-kicker) {
			font-size: 11px;
		}

		.process-item {
			min-height: 72px;
			grid-template-columns: 34px 1fr 18px;
			gap: 7px;
		}

		.process-item p {
			max-width: 290px;
			line-height: 1.6;
		}

		.contact-section {
			padding-top: 70px;
			padding-bottom: 70px;
		}

		.contact-card {
			min-height: 415px;
		}

		.contact-content {
			padding: 43px 26px 64px;
		}

		.contact-content h2 {
			font-size: 42px;
		}

		.contact-description {
			max-width: 235px;
			line-height: 1.7;
		}

		.contact-decoration {
			top: auto;
			right: -39px;
			bottom: 2px;
			transform: scale(0.62);
			transform-origin: right bottom;
		}

		.orb-a {
			top: auto;
			right: -220px;
			bottom: -390px;
		}

		.orb-b {
			top: auto;
			right: -155px;
			bottom: -316px;
		}

		.contact-signature {
			right: auto;
			bottom: 20px;
			left: 26px;
			font-size: 7px;
		}

		.site-footer {
			min-height: 142px;
			display: grid;
			grid-template-columns: 1fr auto;
			gap: 10px;
			padding-block: 24px;
		}

		.site-footer > p {
			grid-column: 1 / -1;
			grid-row: 2;
		}

		.copyright {
			grid-column: 1;
			grid-row: 3;
		}

		.instagram-link {
			grid-column: 2;
			grid-row: 3;
		}
	}

	@media (prefers-reduced-motion: reduce) {
		:global(html) {
			scroll-behavior: auto;
		}

		:global(*),
		:global(*::before),
		:global(*::after) {
			transition-duration: 0.01ms !important;
		}
	}
</style>
