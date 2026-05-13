<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>מפתח הצפון - מנעולן רכב חיפה והקריות | זמינים 24/7</title>
<meta name="description" content="מנעולן רכב מקצועי בחיפה והקריות. פריצת רכבים, שכפול מפתחות, תכנות אימובילייזר. שירות 24/7. ניסיון רב, ציוד מתקדם, אמינות מלאה.">

<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Heebo:wght@300;400;500;600;700;800;900&family=Frank+Ruhl+Libre:wght@400;500;700;900&display=swap" rel="stylesheet">

<style>
:root {
  --navy-darkest: #050d1a;
  --navy-dark: #0a1929;
  --navy: #0F2540;
  --navy-light: #1B3A5C;
  --gold: #C9A961;
  --gold-bright: #D4B25E;
  --gold-deep: #A6873E;
  --gold-soft: rgba(201, 169, 97, 0.15);
  --white: #ffffff;
  --text-soft: rgba(255, 255, 255, 0.75);
  --text-dim: rgba(255, 255, 255, 0.5);
  --blue-glow: #5DADE2;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  font-family: 'Heebo', sans-serif;
  background: var(--navy-darkest);
  color: var(--white);
  overflow-x: hidden;
  line-height: 1.6;
}

/* ============ Background atmosphere ============ */
.bg-grid {
  position: fixed;
  inset: 0;
  background-image: 
    linear-gradient(rgba(93, 173, 226, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(93, 173, 226, 0.03) 1px, transparent 1px);
  background-size: 80px 80px;
  pointer-events: none;
  z-index: 0;
}

.bg-glow {
  position: fixed;
  width: 600px;
  height: 600px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(201, 169, 97, 0.12), transparent 70%);
  filter: blur(80px);
  pointer-events: none;
  z-index: 0;
  animation: drift 20s ease-in-out infinite;
}

.bg-glow-1 { top: -200px; right: -200px; }
.bg-glow-2 { 
  bottom: -200px; 
  left: -200px; 
  background: radial-gradient(circle, rgba(93, 173, 226, 0.1), transparent 70%);
  animation-delay: -10s;
}

@keyframes drift {
  0%, 100% { transform: translate(0, 0); }
  50% { transform: translate(50px, -50px); }
}

/* ============ Navigation ============ */
.nav {
  position: fixed;
  top: 0;
  width: 100%;
  z-index: 100;
  padding: 20px 50px;
  background: rgba(5, 13, 26, 0.85);
  backdrop-filter: blur(20px);
  border-bottom: 1px solid rgba(201, 169, 97, 0.15);
  transition: all 0.4s ease;
}

.nav-inner {
  max-width: 1400px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  display: flex;
  align-items: center;
  gap: 12px;
}

.logo-mark {
  width: 44px;
  height: 44px;
  border: 2px solid var(--gold);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}

.logo-mark::after {
  content: '';
  position: absolute;
  inset: 4px;
  border: 1px dashed rgba(201, 169, 97, 0.4);
  border-radius: 50%;
}

.logo-key {
  width: 18px;
  height: 24px;
  border: 2px solid var(--gold);
  border-radius: 6px;
  position: relative;
}

.logo-key::before {
  content: '';
  position: absolute;
  bottom: -8px;
  left: 50%;
  transform: translateX(-50%);
  width: 8px;
  height: 8px;
  background: var(--gold);
  border-radius: 2px;
}

.logo-text {
  font-family: 'Frank Ruhl Libre', serif;
  font-size: 22px;
  font-weight: 700;
  color: var(--white);
}

.logo-text span {
  color: var(--gold);
  display: block;
  font-size: 11px;
  font-weight: 400;
  letter-spacing: 4px;
  font-family: 'Heebo', sans-serif;
}

.nav-links {
  display: flex;
  gap: 35px;
  align-items: center;
}

.nav-links a {
  color: var(--text-soft);
  text-decoration: none;
  font-size: 15px;
  font-weight: 500;
  transition: color 0.3s;
  position: relative;
}

.nav-links a:hover {
  color: var(--gold);
}

.nav-links a::after {
  content: '';
  position: absolute;
  bottom: -6px;
  right: 0;
  width: 0;
  height: 1px;
  background: var(--gold);
  transition: width 0.3s;
}

.nav-links a:hover::after {
  width: 100%;
}

.nav-cta {
  background: linear-gradient(135deg, var(--gold-deep), var(--gold-bright));
  color: var(--navy);
  padding: 12px 28px;
  border-radius: 30px;
  font-weight: 700;
  font-size: 14px;
  border: none;
  cursor: pointer;
  transition: all 0.3s;
  display: flex;
  align-items: center;
  gap: 8px;
  text-decoration: none;
}

.nav-cta:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 30px rgba(201, 169, 97, 0.4);
}

.mobile-menu {
  display: none;
  background: transparent;
  border: 1px solid var(--gold);
  color: var(--gold);
  width: 40px;
  height: 40px;
  border-radius: 8px;
  cursor: pointer;
  font-size: 20px;
}

/* ============ HERO ============ */
.hero {
  min-height: 100vh;
  position: relative;
  padding: 140px 50px 80px;
  display: flex;
  align-items: center;
  overflow: hidden;
}

.hero::before {
  content: '';
  position: absolute;
  inset: 0;
  background: 
    radial-gradient(ellipse at top right, rgba(201, 169, 97, 0.08), transparent 50%),
    radial-gradient(ellipse at bottom left, rgba(93, 173, 226, 0.06), transparent 50%);
  z-index: 1;
}

/* Honeycomb pattern */
.hero-honeycomb {
  position: absolute;
  top: 0;
  right: 0;
  width: 50%;
  height: 100%;
  opacity: 0.08;
  z-index: 1;
  background-image: 
    radial-gradient(circle at 50% 50%, var(--gold) 1px, transparent 1.5px);
  background-size: 30px 30px;
}

.hero-inner {
  max-width: 1400px;
  margin: 0 auto;
  width: 100%;
  position: relative;
  z-index: 2;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
  align-items: center;
}

.hero-content {
  animation: fadeInRight 1s ease-out;
}

@keyframes fadeInRight {
  from { opacity: 0; transform: translateX(40px); }
  to { opacity: 1; transform: translateX(0); }
}

.hero-tag {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 8px 20px;
  background: rgba(201, 169, 97, 0.1);
  border: 1px solid rgba(201, 169, 97, 0.3);
  border-radius: 30px;
  font-size: 13px;
  letter-spacing: 4px;
  color: var(--gold);
  margin-bottom: 30px;
  font-weight: 500;
}

.hero-tag-dot {
  width: 8px;
  height: 8px;
  background: var(--gold);
  border-radius: 50%;
  animation: pulse-dot 2s infinite;
}

@keyframes pulse-dot {
  0%, 100% { box-shadow: 0 0 0 0 rgba(201, 169, 97, 0.7); }
  50% { box-shadow: 0 0 0 10px rgba(201, 169, 97, 0); }
}

.hero h1 {
  font-family: 'Frank Ruhl Libre', serif;
  font-size: clamp(48px, 7vw, 96px);
  line-height: 0.95;
  font-weight: 900;
  margin-bottom: 30px;
  letter-spacing: -2px;
}

.hero h1 .gold {
  background: linear-gradient(135deg, var(--gold-bright), var(--gold-deep));
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  display: block;
}

.hero p {
  font-size: 19px;
  color: var(--text-soft);
  margin-bottom: 40px;
  max-width: 500px;
  line-height: 1.7;
}

.hero-cta {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
}

.btn-primary, .btn-secondary {
  padding: 18px 36px;
  border-radius: 50px;
  font-size: 16px;
  font-weight: 700;
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  gap: 10px;
  cursor: pointer;
  border: none;
  transition: all 0.3s;
  font-family: 'Heebo', sans-serif;
}

.btn-primary {
  background: linear-gradient(135deg, var(--gold-deep), var(--gold-bright));
  color: var(--navy);
  box-shadow: 0 10px 30px rgba(201, 169, 97, 0.3);
}

.btn-primary:hover {
  transform: translateY(-3px);
  box-shadow: 0 15px 40px rgba(201, 169, 97, 0.5);
}

.btn-secondary {
  background: transparent;
  border: 2px solid var(--gold);
  color: var(--gold);
}

.btn-secondary:hover {
  background: var(--gold);
  color: var(--navy);
}

/* Hero visual side */
.hero-visual {
  position: relative;
  height: 600px;
  display: flex;
  align-items: center;
  justify-content: center;
  animation: fadeInLeft 1.2s ease-out;
}

@keyframes fadeInLeft {
  from { opacity: 0; transform: translateX(-40px); }
  to { opacity: 1; transform: translateX(0); }
}

.key-ring {
  position: absolute;
  width: 500px;
  height: 500px;
  border: 3px solid var(--gold);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.key-ring::before {
  content: '';
  position: absolute;
  inset: 15px;
  border: 1px dashed rgba(201, 169, 97, 0.3);
  border-radius: 50%;
}

.key-ring-pulse {
  position: absolute;
  inset: -20px;
  border: 2px solid var(--blue-glow);
  border-radius: 50%;
  opacity: 0;
  animation: ring-pulse 3s infinite;
}

.key-ring-pulse:nth-child(2) {
  animation-delay: 1s;
}

@keyframes ring-pulse {
  0% { transform: scale(0.8); opacity: 0.8; }
  100% { transform: scale(1.2); opacity: 0; }
}

.key-fob {
  width: 180px;
  height: 240px;
  background: linear-gradient(135deg, var(--navy-light), var(--navy));
  border: 3px solid var(--gold);
  border-radius: 32px;
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 30px 0;
  box-shadow: 
    0 0 60px rgba(201, 169, 97, 0.2),
    inset 0 0 30px rgba(0, 0, 0, 0.3);
  z-index: 2;
}

.key-fob-screen {
  width: 130px;
  height: 55px;
  background: var(--navy-darkest);
  border: 1px solid rgba(93, 173, 226, 0.5);
  border-radius: 6px;
  position: relative;
  overflow: hidden;
  margin-bottom: 20px;
}

.scan-line {
  position: absolute;
  left: 0;
  width: 100%;
  height: 3px;
  background: linear-gradient(90deg, transparent, var(--blue-glow), transparent);
  animation: scan 2s linear infinite;
}

@keyframes scan {
  0% { top: -3px; }
  100% { top: 55px; }
}

.key-fob-icon {
  width: 50px;
  height: 50px;
  border: 3px solid var(--gold);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 15px 0;
}

.key-fob-icon::before {
  content: '';
  width: 14px;
  height: 18px;
  border: 2.5px solid var(--gold);
  border-bottom: none;
  border-radius: 6px 6px 0 0;
}

.key-fob-icon::after {
  content: '';
  position: absolute;
  width: 16px;
  height: 4px;
  background: var(--gold);
  margin-top: 9px;
  border-radius: 2px;
}

.key-fob-btn {
  padding: 8px 24px;
  background: var(--gold);
  color: var(--navy);
  border-radius: 30px;
  font-size: 11px;
  font-weight: 800;
  letter-spacing: 2px;
  margin-top: 10px;
}

.key-corners {
  position: absolute;
  inset: -10px;
  pointer-events: none;
}

.corner {
  position: absolute;
  width: 25px;
  height: 25px;
  border: 3px solid var(--gold);
}

.corner.tl { top: 0; right: 0; border-bottom: none; border-left: none; }
.corner.tr { top: 0; left: 0; border-bottom: none; border-right: none; }
.corner.bl { bottom: 0; right: 0; border-top: none; border-left: none; }
.corner.br { bottom: 0; left: 0; border-top: none; border-right: none; }

/* Stats bar */
.stats {
  position: relative;
  z-index: 2;
  padding: 60px 50px;
  border-top: 1px solid rgba(201, 169, 97, 0.15);
  border-bottom: 1px solid rgba(201, 169, 97, 0.15);
  background: rgba(15, 37, 64, 0.4);
}

.stats-inner {
  max-width: 1400px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 40px;
}

.stat {
  text-align: center;
  position: relative;
}

.stat:not(:last-child)::after {
  content: '';
  position: absolute;
  top: 10%;
  left: -20px;
  width: 1px;
  height: 80%;
  background: linear-gradient(to bottom, transparent, var(--gold), transparent);
  opacity: 0.4;
}

.stat-number {
  font-family: 'Frank Ruhl Libre', serif;
  font-size: 56px;
  font-weight: 900;
  background: linear-gradient(135deg, var(--gold-bright), var(--gold-deep));
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  line-height: 1;
  margin-bottom: 10px;
}

.stat-label {
  color: var(--text-soft);
  font-size: 14px;
  letter-spacing: 2px;
  font-weight: 500;
}

/* ============ Section base ============ */
.section {
  padding: 100px 50px;
  position: relative;
  z-index: 2;
}

.section-inner {
  max-width: 1400px;
  margin: 0 auto;
}

.section-header {
  text-align: center;
  margin-bottom: 70px;
}

.section-eyebrow {
  display: inline-block;
  font-size: 13px;
  letter-spacing: 6px;
  color: var(--gold);
  font-weight: 600;
  margin-bottom: 20px;
}

.section-eyebrow::before,
.section-eyebrow::after {
  content: '';
  display: inline-block;
  width: 30px;
  height: 1px;
  background: var(--gold);
  vertical-align: middle;
  margin: 0 15px;
}

.section h2 {
  font-family: 'Frank Ruhl Libre', serif;
  font-size: clamp(36px, 5vw, 60px);
  font-weight: 900;
  line-height: 1.1;
  margin-bottom: 20px;
}

.section h2 .gold {
  background: linear-gradient(135deg, var(--gold-bright), var(--gold-deep));
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.section-sub {
  font-size: 18px;
  color: var(--text-soft);
  max-width: 600px;
  margin: 0 auto;
}

/* ============ Services ============ */
.services-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 30px;
}

.service-card {
  background: linear-gradient(135deg, rgba(15, 37, 64, 0.8), rgba(10, 25, 41, 0.6));
  border: 1px solid rgba(201, 169, 97, 0.2);
  border-radius: 16px;
  padding: 40px 35px;
  position: relative;
  transition: all 0.4s;
  overflow: hidden;
}

.service-card::before {
  content: '';
  position: absolute;
  top: 0;
  right: 0;
  width: 60px;
  height: 60px;
  background: linear-gradient(135deg, var(--gold), transparent);
  opacity: 0.1;
  border-radius: 0 16px 0 60px;
}

.service-card:hover {
  border-color: var(--gold);
  transform: translateY(-5px);
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.4);
}

.service-icon {
  width: 64px;
  height: 64px;
  border: 2px solid var(--gold);
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 24px;
  position: relative;
  background: rgba(201, 169, 97, 0.05);
}

.service-icon svg {
  width: 32px;
  height: 32px;
  stroke: var(--gold);
  fill: none;
  stroke-width: 2;
}

.service-card h3 {
  font-family: 'Frank Ruhl Libre', serif;
  font-size: 26px;
  font-weight: 700;
  margin-bottom: 14px;
  color: var(--white);
}

.service-card p {
  color: var(--text-soft);
  font-size: 15px;
  line-height: 1.7;
  margin-bottom: 20px;
}

.service-price {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 20px;
  border-top: 1px dashed rgba(201, 169, 97, 0.3);
}

.service-price-label {
  font-size: 13px;
  color: var(--text-dim);
  letter-spacing: 2px;
}

.service-price-value {
  font-family: 'Frank Ruhl Libre', serif;
  font-size: 24px;
  font-weight: 700;
  color: var(--gold);
}

.service-price-value small {
  font-size: 14px;
  font-weight: 400;
  color: var(--text-dim);
}

/* ============ Why us ============ */
.why {
  background: linear-gradient(180deg, transparent, rgba(15, 37, 64, 0.3), transparent);
}

.why-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 80px;
  align-items: center;
}

.why-image {
  position: relative;
  aspect-ratio: 1;
  display: flex;
  align-items: center;
  justify-content: center;
}

.why-image::before {
  content: '';
  position: absolute;
  inset: 0;
  border: 2px solid var(--gold);
  border-radius: 50%;
  opacity: 0.3;
}

.why-image::after {
  content: '';
  position: absolute;
  inset: 30px;
  border: 1px dashed var(--gold);
  border-radius: 50%;
  opacity: 0.4;
  animation: rotate 30s linear infinite;
}

@keyframes rotate {
  to { transform: rotate(360deg); }
}

.why-emblem {
  width: 70%;
  height: 70%;
  background: linear-gradient(135deg, var(--navy-light), var(--navy));
  border: 3px solid var(--gold);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
  box-shadow: 0 0 80px rgba(201, 169, 97, 0.2);
}

.why-emblem-inner {
  text-align: center;
}

.why-emblem-num {
  font-family: 'Frank Ruhl Libre', serif;
  font-size: 120px;
  font-weight: 900;
  background: linear-gradient(135deg, var(--gold-bright), var(--gold-deep));
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  line-height: 1;
}

.why-emblem-text {
  color: var(--gold);
  font-size: 14px;
  letter-spacing: 4px;
  margin-top: 10px;
}

.feature-list {
  list-style: none;
}

.feature-item {
  display: flex;
  gap: 24px;
  padding: 24px 0;
  border-bottom: 1px solid rgba(201, 169, 97, 0.15);
  align-items: flex-start;
}

.feature-item:last-child {
  border-bottom: none;
}

.feature-num {
  font-family: 'Frank Ruhl Libre', serif;
  font-size: 36px;
  font-weight: 900;
  color: var(--gold);
  line-height: 1;
  min-width: 60px;
  opacity: 0.5;
}

.feature-content h4 {
  font-family: 'Frank Ruhl Libre', serif;
  font-size: 22px;
  margin-bottom: 8px;
  color: var(--white);
}

.feature-content p {
  color: var(--text-soft);
  font-size: 15px;
  line-height: 1.7;
}

/* ============ Booking Form ============ */
.booking {
  background: linear-gradient(180deg, rgba(10, 25, 41, 0.5), rgba(15, 37, 64, 0.3));
  border-top: 1px solid rgba(201, 169, 97, 0.15);
  border-bottom: 1px solid rgba(201, 169, 97, 0.15);
}

.booking-wrap {
  max-width: 1000px;
  margin: 0 auto;
  background: linear-gradient(135deg, rgba(15, 37, 64, 0.9), rgba(10, 25, 41, 0.7));
  border: 1px solid rgba(201, 169, 97, 0.3);
  border-radius: 20px;
  padding: 60px;
  position: relative;
}

.booking-wrap::before,
.booking-wrap::after {
  content: '';
  position: absolute;
  width: 40px;
  height: 40px;
  border: 3px solid var(--gold);
}

.booking-wrap::before {
  top: -2px;
  right: -2px;
  border-bottom: none;
  border-left: none;
  border-radius: 0 20px 0 0;
}

.booking-wrap::after {
  bottom: -2px;
  left: -2px;
  border-top: none;
  border-right: none;
  border-radius: 0 0 0 20px;
}

.booking-progress {
  display: flex;
  justify-content: space-between;
  margin-bottom: 50px;
  position: relative;
}

.booking-progress::before {
  content: '';
  position: absolute;
  top: 18px;
  right: 18px;
  left: 18px;
  height: 2px;
  background: rgba(201, 169, 97, 0.2);
  z-index: 0;
}

.booking-progress::after {
  content: '';
  position: absolute;
  top: 18px;
  right: 18px;
  width: var(--progress, 0%);
  height: 2px;
  background: linear-gradient(90deg, var(--gold-bright), var(--gold-deep));
  z-index: 1;
  transition: width 0.4s;
}

.step {
  text-align: center;
  position: relative;
  z-index: 2;
  flex: 1;
}

.step-circle {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  background: var(--navy-dark);
  border: 2px solid rgba(201, 169, 97, 0.3);
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 10px;
  font-weight: 700;
  font-size: 14px;
  color: var(--text-dim);
  transition: all 0.3s;
}

.step.active .step-circle {
  background: linear-gradient(135deg, var(--gold-bright), var(--gold-deep));
  border-color: var(--gold);
  color: var(--navy);
  box-shadow: 0 0 20px rgba(201, 169, 97, 0.4);
}

.step.done .step-circle {
  background: var(--gold-deep);
  border-color: var(--gold);
  color: var(--navy);
}

.step-label {
  font-size: 12px;
  color: var(--text-dim);
  letter-spacing: 1px;
}

.step.active .step-label {
  color: var(--gold);
}

.form-step {
  display: none;
  animation: fadeIn 0.4s;
}

.form-step.active {
  display: block;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.form-step h3 {
  font-family: 'Frank Ruhl Libre', serif;
  font-size: 32px;
  margin-bottom: 10px;
  color: var(--white);
}

.form-step-sub {
  color: var(--text-soft);
  margin-bottom: 35px;
  font-size: 15px;
}

.form-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
  margin-bottom: 20px;
}

.form-group {
  margin-bottom: 20px;
}

.form-group.full {
  grid-column: 1 / -1;
}

.form-label {
  display: block;
  font-size: 13px;
  color: var(--gold);
  margin-bottom: 8px;
  letter-spacing: 1px;
  font-weight: 500;
}

.form-label .req {
  color: #ff6b6b;
}

.form-input, .form-select, .form-textarea {
  width: 100%;
  padding: 14px 18px;
  background: rgba(5, 13, 26, 0.6);
  border: 1px solid rgba(201, 169, 97, 0.2);
  border-radius: 10px;
  color: var(--white);
  font-size: 15px;
  font-family: 'Heebo', sans-serif;
  transition: all 0.3s;
  text-align: right;
}

.form-input:focus, .form-select:focus, .form-textarea:focus {
  outline: none;
  border-color: var(--gold);
  background: rgba(5, 13, 26, 0.9);
  box-shadow: 0 0 0 3px rgba(201, 169, 97, 0.15);
}

.form-input::placeholder {
  color: var(--text-dim);
}

.form-textarea {
  min-height: 120px;
  resize: vertical;
  font-family: 'Heebo', sans-serif;
}

.form-select {
  cursor: pointer;
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='%23C9A961' d='M6 9L1 4h10z'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: 18px center;
  padding-left: 40px;
}

.form-select option {
  background: var(--navy-dark);
  color: var(--white);
}

/* Service type selection */
.service-options {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 14px;
  margin-bottom: 30px;
}

.service-option {
  position: relative;
}

.service-option input {
  position: absolute;
  opacity: 0;
}

.service-option label {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 18px 20px;
  background: rgba(5, 13, 26, 0.6);
  border: 1px solid rgba(201, 169, 97, 0.2);
  border-radius: 10px;
  cursor: pointer;
  transition: all 0.3s;
}

.service-option input:checked + label {
  border-color: var(--gold);
  background: rgba(201, 169, 97, 0.1);
  box-shadow: 0 0 0 3px rgba(201, 169, 97, 0.15);
}

.service-option-icon {
  width: 40px;
  height: 40px;
  border: 1.5px solid var(--gold);
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.service-option-icon svg {
  width: 22px;
  height: 22px;
  stroke: var(--gold);
  fill: none;
  stroke-width: 2;
}

.service-option-text {
  flex: 1;
}

.service-option-name {
  font-weight: 600;
  font-size: 15px;
  margin-bottom: 2px;
}

.service-option-price {
  font-size: 12px;
  color: var(--gold);
  letter-spacing: 1px;
}

/* File upload */
.upload-zone {
  border: 2px dashed rgba(201, 169, 97, 0.4);
  border-radius: 12px;
  padding: 40px;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s;
  background: rgba(5, 13, 26, 0.4);
  position: relative;
}

.upload-zone:hover {
  border-color: var(--gold);
  background: rgba(201, 169, 97, 0.05);
}

.upload-zone.has-file {
  border-style: solid;
  border-color: var(--gold);
  background: rgba(201, 169, 97, 0.08);
}

.upload-icon {
  width: 50px;
  height: 50px;
  margin: 0 auto 15px;
  border: 2px solid var(--gold);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.upload-icon svg {
  width: 24px;
  height: 24px;
  stroke: var(--gold);
  fill: none;
  stroke-width: 2;
}

.upload-text {
  font-size: 15px;
  color: var(--white);
  margin-bottom: 6px;
  font-weight: 500;
}

.upload-hint {
  font-size: 12px;
  color: var(--text-dim);
  letter-spacing: 1px;
}

.upload-preview {
  display: none;
  margin-top: 15px;
  padding: 12px;
  background: rgba(5, 13, 26, 0.5);
  border-radius: 8px;
  font-size: 13px;
  color: var(--gold);
}

.upload-zone.has-file .upload-preview {
  display: block;
}

input[type="file"] {
  display: none;
}

/* Time slots */
.time-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
  margin-top: 10px;
}

.time-slot {
  padding: 12px;
  border: 1px solid rgba(201, 169, 97, 0.3);
  border-radius: 8px;
  text-align: center;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.3s;
  background: rgba(5, 13, 26, 0.4);
}

.time-slot:hover {
  border-color: var(--gold);
  color: var(--gold);
}

.time-slot.selected {
  background: linear-gradient(135deg, var(--gold-deep), var(--gold-bright));
  color: var(--navy);
  border-color: var(--gold);
  font-weight: 700;
}

/* Urgency selector */
.urgency-options {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}

.urgency-option input { position: absolute; opacity: 0; }

.urgency-option label {
  display: block;
  padding: 16px;
  border: 1.5px solid rgba(201, 169, 97, 0.3);
  border-radius: 10px;
  text-align: center;
  cursor: pointer;
  transition: all 0.3s;
  background: rgba(5, 13, 26, 0.4);
}

.urgency-option input:checked + label {
  border-color: var(--gold);
  background: rgba(201, 169, 97, 0.1);
}

.urgency-option .ico {
  font-size: 24px;
  margin-bottom: 6px;
}

.urgency-option .name {
  font-size: 14px;
  font-weight: 600;
}

.urgency-option .hint {
  font-size: 11px;
  color: var(--text-dim);
  margin-top: 3px;
}

/* Step buttons */
.step-buttons {
  display: flex;
  gap: 16px;
  justify-content: space-between;
  margin-top: 40px;
  padding-top: 30px;
  border-top: 1px solid rgba(201, 169, 97, 0.15);
}

.btn-step {
  padding: 14px 32px;
  border-radius: 30px;
  font-weight: 700;
  font-size: 15px;
  cursor: pointer;
  border: none;
  transition: all 0.3s;
  font-family: 'Heebo', sans-serif;
  display: flex;
  align-items: center;
  gap: 8px;
}

.btn-step-next {
  background: linear-gradient(135deg, var(--gold-deep), var(--gold-bright));
  color: var(--navy);
  margin-right: auto;
}

.btn-step-next:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 25px rgba(201, 169, 97, 0.3);
}

.btn-step-prev {
  background: transparent;
  border: 1.5px solid rgba(201, 169, 97, 0.3);
  color: var(--text-soft);
}

.btn-step-prev:hover {
  border-color: var(--gold);
  color: var(--gold);
}

/* Success message */
.form-success {
  display: none;
  text-align: center;
  padding: 40px 20px;
}

.form-success.show {
  display: block;
  animation: fadeIn 0.5s;
}

.success-icon {
  width: 80px;
  height: 80px;
  border: 3px solid var(--gold);
  border-radius: 50%;
  margin: 0 auto 25px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(201, 169, 97, 0.1);
}

.success-icon svg {
  width: 40px;
  height: 40px;
  stroke: var(--gold);
  fill: none;
  stroke-width: 3;
}

.form-success h3 {
  font-family: 'Frank Ruhl Libre', serif;
  font-size: 32px;
  margin-bottom: 15px;
  color: var(--white);
}

.form-success p {
  color: var(--text-soft);
  margin-bottom: 30px;
  font-size: 16px;
}

/* ============ Testimonials ============ */
.testimonials-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 30px;
}

.testimonial {
  background: linear-gradient(135deg, rgba(15, 37, 64, 0.6), rgba(10, 25, 41, 0.4));
  border: 1px solid rgba(201, 169, 97, 0.2);
  border-radius: 16px;
  padding: 35px 30px;
  position: relative;
}

.testimonial-quote {
  font-family: 'Frank Ruhl Libre', serif;
  font-size: 80px;
  color: var(--gold);
  line-height: 0.5;
  margin-bottom: 10px;
  opacity: 0.4;
  font-weight: 900;
}

.testimonial-text {
  font-size: 15px;
  line-height: 1.8;
  color: var(--text-soft);
  margin-bottom: 25px;
}

.testimonial-author {
  display: flex;
  align-items: center;
  gap: 14px;
  padding-top: 20px;
  border-top: 1px solid rgba(201, 169, 97, 0.15);
}

.author-avatar {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--gold-deep), var(--gold-bright));
  color: var(--navy);
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: 800;
  font-size: 18px;
}

.author-name {
  font-weight: 600;
  font-size: 15px;
}

.author-loc {
  font-size: 12px;
  color: var(--text-dim);
  letter-spacing: 1px;
}

.stars {
  display: flex;
  gap: 2px;
  margin-bottom: 14px;
}

.star {
  color: var(--gold);
  font-size: 16px;
}

/* ============ FAQ ============ */
.faq {
  max-width: 800px;
  margin: 0 auto;
}

.faq-item {
  border: 1px solid rgba(201, 169, 97, 0.2);
  border-radius: 12px;
  margin-bottom: 14px;
  overflow: hidden;
  transition: all 0.3s;
  background: rgba(15, 37, 64, 0.4);
}

.faq-item.open {
  border-color: var(--gold);
  background: rgba(15, 37, 64, 0.7);
}

.faq-q {
  padding: 22px 28px;
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-weight: 600;
  font-size: 16px;
  user-select: none;
}

.faq-q-icon {
  width: 28px;
  height: 28px;
  border: 1.5px solid var(--gold);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.3s;
  flex-shrink: 0;
}

.faq-q-icon::before {
  content: '+';
  color: var(--gold);
  font-size: 18px;
  font-weight: 300;
}

.faq-item.open .faq-q-icon {
  background: var(--gold);
  transform: rotate(45deg);
}

.faq-item.open .faq-q-icon::before {
  color: var(--navy);
}

.faq-a {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.4s ease;
}

.faq-item.open .faq-a {
  max-height: 200px;
}

.faq-a-inner {
  padding: 0 28px 22px;
  color: var(--text-soft);
  line-height: 1.7;
  font-size: 15px;
}

/* ============ Contact / Footer ============ */
.contact {
  background: linear-gradient(180deg, transparent, rgba(15, 37, 64, 0.5));
}

.contact-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 60px;
}

.contact-info h2 {
  text-align: right;
}

.contact-cards {
  display: grid;
  gap: 16px;
  margin-top: 40px;
}

.contact-card {
  display: flex;
  align-items: center;
  gap: 20px;
  padding: 20px 24px;
  background: rgba(15, 37, 64, 0.5);
  border: 1px solid rgba(201, 169, 97, 0.2);
  border-radius: 14px;
  transition: all 0.3s;
  text-decoration: none;
  color: inherit;
}

.contact-card:hover {
  border-color: var(--gold);
  transform: translateX(-5px);
}

.contact-card-icon {
  width: 50px;
  height: 50px;
  border: 1.5px solid var(--gold);
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.contact-card-icon svg {
  width: 24px;
  height: 24px;
  stroke: var(--gold);
  fill: none;
  stroke-width: 2;
}

.contact-card-label {
  font-size: 12px;
  color: var(--text-dim);
  letter-spacing: 2px;
  margin-bottom: 4px;
}

.contact-card-value {
  font-size: 18px;
  font-weight: 600;
  color: var(--white);
}

.contact-hours {
  background: linear-gradient(135deg, var(--navy-light), var(--navy));
  border: 1px solid var(--gold);
  border-radius: 16px;
  padding: 40px;
  position: relative;
  overflow: hidden;
}

.contact-hours::before {
  content: '';
  position: absolute;
  top: -50%;
  right: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(201, 169, 97, 0.1), transparent 60%);
}

.hours-badge {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  background: rgba(201, 169, 97, 0.15);
  padding: 8px 18px;
  border-radius: 25px;
  font-size: 12px;
  letter-spacing: 3px;
  color: var(--gold);
  margin-bottom: 20px;
  position: relative;
}

.hours-dot {
  width: 8px;
  height: 8px;
  background: #4ade80;
  border-radius: 50%;
  box-shadow: 0 0 0 0 rgba(74, 222, 128, 0.7);
  animation: pulse-green 2s infinite;
}

@keyframes pulse-green {
  0%, 100% { box-shadow: 0 0 0 0 rgba(74, 222, 128, 0.7); }
  50% { box-shadow: 0 0 0 10px rgba(74, 222, 128, 0); }
}

.hours-title {
  font-family: 'Frank Ruhl Libre', serif;
  font-size: 36px;
  font-weight: 800;
  margin-bottom: 15px;
  position: relative;
}

.hours-text {
  color: var(--text-soft);
  font-size: 16px;
  line-height: 1.7;
  position: relative;
}

.hours-divider {
  height: 1px;
  background: rgba(201, 169, 97, 0.2);
  margin: 25px 0;
  position: relative;
}

.coverage-areas {
  position: relative;
}

.coverage-title {
  font-size: 13px;
  color: var(--gold);
  letter-spacing: 3px;
  margin-bottom: 14px;
}

.coverage-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.coverage-tag {
  padding: 6px 14px;
  background: rgba(201, 169, 97, 0.1);
  border: 1px solid rgba(201, 169, 97, 0.3);
  border-radius: 20px;
  font-size: 13px;
  color: var(--text-soft);
}

/* Footer */
.footer {
  padding: 60px 50px 30px;
  border-top: 1px solid rgba(201, 169, 97, 0.15);
  text-align: center;
  position: relative;
  z-index: 2;
}

.footer-logo {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 20px;
}

.footer p {
  color: var(--text-dim);
  font-size: 13px;
  letter-spacing: 1px;
}

.footer-divider {
  width: 60px;
  height: 1px;
  background: var(--gold);
  margin: 20px auto;
  opacity: 0.5;
}

/* ============ Floating WhatsApp ============ */
.wa-float {
  position: fixed;
  bottom: 30px;
  left: 30px;
  width: 65px;
  height: 65px;
  background: #25D366;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 99;
  box-shadow: 0 8px 25px rgba(37, 211, 102, 0.4);
  transition: all 0.3s;
  text-decoration: none;
  animation: wa-pulse 2.5s infinite;
}

@keyframes wa-pulse {
  0%, 100% { box-shadow: 0 8px 25px rgba(37, 211, 102, 0.4), 0 0 0 0 rgba(37, 211, 102, 0.6); }
  50% { box-shadow: 0 8px 25px rgba(37, 211, 102, 0.4), 0 0 0 20px rgba(37, 211, 102, 0); }
}

.wa-float:hover {
  transform: scale(1.1);
}

.wa-float svg {
  width: 32px;
  height: 32px;
  fill: white;
}

.wa-tooltip {
  position: absolute;
  right: 75px;
  top: 50%;
  transform: translateY(-50%);
  background: var(--navy-dark);
  color: var(--white);
  padding: 10px 18px;
  border-radius: 25px;
  font-size: 13px;
  white-space: nowrap;
  border: 1px solid var(--gold);
  opacity: 0;
  pointer-events: none;
  transition: all 0.3s;
}

.wa-float:hover .wa-tooltip {
  opacity: 1;
  right: 80px;
}

/* ============ Responsive ============ */
@media (max-width: 1024px) {
  .hero-inner { grid-template-columns: 1fr; gap: 40px; }
  .hero-visual { height: 400px; }
  .key-ring { width: 350px; height: 350px; }
  .stats-inner { grid-template-columns: repeat(2, 1fr); gap: 30px; }
  .stat:nth-child(2)::after { display: none; }
  .services-grid { grid-template-columns: repeat(2, 1fr); }
  .why-grid, .contact-grid { grid-template-columns: 1fr; }
  .testimonials-grid { grid-template-columns: 1fr; }
}

@media (max-width: 720px) {
  .nav { padding: 15px 20px; }
  .nav-links { display: none; }
  .mobile-menu { display: flex; align-items: center; justify-content: center; }
  .hero { padding: 110px 20px 60px; }
  .section { padding: 70px 20px; }
  .stats { padding: 40px 20px; }
  .stats-inner { grid-template-columns: 1fr 1fr; gap: 30px; }
  .stat::after { display: none; }
  .services-grid { grid-template-columns: 1fr; }
  .form-grid { grid-template-columns: 1fr; }
  .booking-wrap { padding: 30px 20px; }
  .booking-wrap::before, .booking-wrap::after { display: none; }
  .step-label { font-size: 10px; }
  .time-grid { grid-template-columns: repeat(3, 1fr); }
  .urgency-options { grid-template-columns: 1fr; }
  .service-options { grid-template-columns: 1fr; }
  .stat-number { font-size: 42px; }
  .wa-float { width: 56px; height: 56px; bottom: 20px; left: 20px; }
  .nav-cta span { display: none; }
  .nav-cta { padding: 10px 18px; }
  .hero-cta { flex-direction: column; align-items: stretch; }
  .btn-primary, .btn-secondary { justify-content: center; }
  .step-buttons { flex-direction: column-reverse; }
  .btn-step { width: 100%; justify-content: center; }
}
</style>
</head>
<body>

<div class="bg-grid"></div>
<div class="bg-glow bg-glow-1"></div>
<div class="bg-glow bg-glow-2"></div>

<!-- ===== NAVIGATION ===== -->
<nav class="nav">
  <div class="nav-inner">
    <a href="#" class="logo">
      <div class="logo-mark">
        <div class="logo-key"></div>
      </div>
      <div class="logo-text">
        מפתח הצפון
        <span>AUTOMOTIVE LOCKSMITH</span>
      </div>
    </a>
    <div class="nav-links">
      <a href="#services">שירותים</a>
      <a href="#why">למה אנחנו</a>
      <a href="#booking">קביעת פגישה</a>
      <a href="#testimonials">המלצות</a>
      <a href="#faq">שאלות נפוצות</a>
      <a href="#contact">צרו קשר</a>
    </div>
    <a href="tel:+972508787589" class="nav-cta">
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
      <span>050-8787-589</span>
    </a>
    <button class="mobile-menu" onclick="toggleMobileMenu()">☰</button>
  </div>
</nav>

<!-- ===== HERO ===== -->
<section class="hero">
  <div class="hero-honeycomb"></div>
  <div class="hero-inner">
    <div class="hero-content">
      <div class="hero-tag">
        <span class="hero-tag-dot"></span>
        AUTOMOTIVE LOCKSMITH · חיפה והקריות
      </div>
      <h1>
        מקצוענות.
        <span class="gold">דיוק. מהירות.</span>
      </h1>
      <p>
        מנעולן רכב מקצועי עם ציוד טכנולוגי מתקדם וניסיון רב. פותחים, מתכנתים ומשכפלים מפתחות לכל סוגי הרכב — בכל שעה, בכל מקום בצפון.
      </p>
      <div class="hero-cta">
        <a href="#booking" class="btn-primary">
          קבעו פגישה עכשיו
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M19 12H5M12 19l-7-7 7-7"/></svg>
        </a>
        <a href="https://wa.me/972508787589?text=שלום, נתקעתי ואני זקוק לעזרה דחופה" class="btn-secondary" target="_blank">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor"><path d="M.057 24l1.687-6.163c-1.041-1.804-1.588-3.849-1.587-5.946.003-6.556 5.338-11.891 11.893-11.891 3.181.001 6.167 1.24 8.413 3.488 2.245 2.248 3.481 5.236 3.48 8.414-.003 6.557-5.338 11.892-11.893 11.892-1.99-.001-3.951-.5-5.688-1.448L.057 24zm6.597-3.807c1.676.995 3.276 1.591 5.392 1.592 5.448 0 9.886-4.434 9.889-9.885.002-5.462-4.415-9.89-9.881-9.892-5.452 0-9.887 4.434-9.889 9.884-.001 2.225.651 3.891 1.746 5.634l-.999 3.648 3.742-.981zm11.387-5.464c-.074-.124-.272-.198-.57-.347-.297-.149-1.758-.868-2.031-.967-.272-.099-.47-.149-.669.149-.198.297-.768.967-.941 1.165-.173.198-.347.223-.644.074-.297-.149-1.255-.462-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.297-.347.446-.521.151-.172.2-.296.3-.495.099-.198.05-.372-.025-.521-.075-.148-.669-1.611-.916-2.206-.242-.579-.487-.501-.669-.51l-.57-.01c-.198 0-.52.074-.792.372s-1.04 1.016-1.04 2.479 1.065 2.876 1.213 3.074c.149.198 2.095 3.2 5.076 4.487.709.306 1.263.489 1.694.626.712.226 1.36.194 1.872.118.571-.085 1.758-.719 2.006-1.413.248-.695.248-1.29.173-1.414z"/></svg>
          וואטסאפ חירום
        </a>
      </div>
    </div>

    <div class="hero-visual">
      <div class="key-ring">
        <div class="key-ring-pulse"></div>
        <div class="key-ring-pulse"></div>
      </div>
      <div class="key-fob">
        <div class="key-corners">
          <div class="corner tl"></div>
          <div class="corner tr"></div>
          <div class="corner bl"></div>
          <div class="corner br"></div>
        </div>
        <div class="key-fob-screen">
          <div class="scan-line"></div>
        </div>
        <div class="key-fob-icon"></div>
        <div class="key-fob-btn">UNLOCK</div>
      </div>
    </div>
  </div>
</section>

<!-- ===== STATS ===== -->
<section class="stats">
  <div class="stats-inner">
    <div class="stat">
      <div class="stat-number">+15</div>
      <div class="stat-label">שנות ניסיון</div>
    </div>
    <div class="stat">
      <div class="stat-number">5000+</div>
      <div class="stat-label">לקוחות מרוצים</div>
    </div>
    <div class="stat">
      <div class="stat-number">24/7</div>
      <div class="stat-label">זמינות מלאה</div>
    </div>
    <div class="stat">
      <div class="stat-number">100%</div>
      <div class="stat-label">אחריות מלאה</div>
    </div>
  </div>
</section>

<!-- ===== SERVICES ===== -->
<section class="section" id="services">
  <div class="section-inner">
    <div class="section-header">
      <div class="section-eyebrow">השירותים שלנו</div>
      <h2>פתרון מקצועי <span class="gold">לכל בעיית מפתח</span></h2>
      <p class="section-sub">ציוד מתקדם, ידע טכנולוגי וניסיון של שנים — בשירותכם</p>
    </div>

    <div class="services-grid">
      <div class="service-card">
        <div class="service-icon">
          <svg viewBox="0 0 24 24"><path d="M21 2l-2 2m-7.61 7.61a5.5 5.5 0 1 1-7.778 7.778 5.5 5.5 0 0 1 7.777-7.777zm0 0L15.5 7.5m0 0l3 3L22 7l-3-3m-3.5 3.5L19 4"/></svg>
        </div>
        <h3>פריצת רכב</h3>
        <p>נתקעת ברחוב? המפתחות נעולים בפנים? אנחנו מגיעים תוך דקות, פותחים את הרכב ללא נזק ובמקצועיות מלאה.</p>
        <div class="service-price">
          <span class="service-price-label">החל מ-</span>
          <span class="service-price-value">200<small>₪</small></span>
        </div>
      </div>

      <div class="service-card">
        <div class="service-icon">
          <svg viewBox="0 0 24 24"><rect x="7" y="2" width="10" height="20" rx="3"/><path d="M11 6h2M10 10h4M10 13h4"/><circle cx="12" cy="17" r="1.5"/></svg>
        </div>
        <h3>שכפול מפתח חכם</h3>
        <p>שכפול מפתח עם שלט (אימובילייזר) לכל סוגי הרכב — יפניים, אירופאיים, אמריקאיים וקוריאניים. כולל תכנות במקום.</p>
        <div class="service-price">
          <span class="service-price-label">החל מ-</span>
          <span class="service-price-value">350<small>₪</small></span>
        </div>
      </div>

      <div class="service-card">
        <div class="service-icon">
          <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><path d="M12 6v6l4 2"/></svg>
        </div>
        <h3>תכנות אימובילייזר</h3>
        <p>תכנות והתאמת מפתח חדש למחשב הרכב. עבודה מקצועית עם ציוד דיאגנוסטי מתקדם המתאים לכל היצרנים.</p>
        <div class="service-price">
          <span class="service-price-label">החל מ-</span>
          <span class="service-price-value">450<small>₪</small></span>
        </div>
      </div>

      <div class="service-card">
        <div class="service-icon">
          <svg viewBox="0 0 24 24"><path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"/></svg>
        </div>
        <h3>תיקון מנעולי רכב</h3>
        <p>תיקון, החלפה ושיקום מנעולי דלת, תא מטען וסוויטץ' התנעה. פתרון לכל תקלה — גם המורכבות ביותר.</p>
        <div class="service-price">
          <span class="service-price-label">החל מ-</span>
          <span class="service-price-value">280<small>₪</small></span>
        </div>
      </div>

      <div class="service-card">
        <div class="service-icon">
          <svg viewBox="0 0 24 24"><path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5"/></svg>
        </div>
        <h3>החלפת שלט/סוללה</h3>
        <p>החלפת שלט מקורי או תואם, החלפת סוללה, ותיקון כפתורים שלא מגיבים. שירות מהיר במקום.</p>
        <div class="service-price">
          <span class="service-price-label">החל מ-</span>
          <span class="service-price-value">150<small>₪</small></span>
        </div>
      </div>

      <div class="service-card">
        <div class="service-icon">
          <svg viewBox="0 0 24 24"><path d="M3 12a9 9 0 0 1 9-9 9.75 9.75 0 0 1 6.74 2.74L21 8"/><path d="M21 3v5h-5"/><path d="M21 12a9 9 0 0 1-9 9 9.75 9.75 0 0 1-6.74-2.74L3 16"/><path d="M3 21v-5h5"/></svg>
        </div>
        <h3>שירות חירום 24/7</h3>
        <p>זמינים 24 שעות, 7 ימים בשבוע. הגעה מהירה בכל רחבי חיפה, הקריות, נשר וטירת הכרמל — גם בלילה.</p>
        <div class="service-price">
          <span class="service-price-label">תוספת חירום</span>
          <span class="service-price-value">+80<small>₪</small></span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ===== WHY US ===== -->
<section class="section why" id="why">
  <div class="section-inner">
    <div class="section-header">
      <div class="section-eyebrow">למה לבחור בנו</div>
      <h2>4 סיבות שתעדיפו <span class="gold">דווקא אותנו</span></h2>
    </div>

    <div class="why-grid">
      <div class="why-image">
        <div class="why-emblem">
          <div class="why-emblem-inner">
            <div class="why-emblem-num">15</div>
            <div class="why-emblem-text">שנים מקצועיות</div>
          </div>
        </div>
      </div>

      <ul class="feature-list">
        <li class="feature-item">
          <span class="feature-num">01</span>
          <div class="feature-content">
            <h4>ציוד טכנולוגי מתקדם</h4>
            <p>אנחנו עובדים עם מכשירי דיאגנוסטיקה וציוד תכנות מהדור החדש ביותר — מותאם לכל יצרן וכל מודל.</p>
          </div>
        </li>
        <li class="feature-item">
          <span class="feature-num">02</span>
          <div class="feature-content">
            <h4>הגעה מהירה — תוך 30 דקות</h4>
            <p>פריסה רחבה בחיפה, הקריות והסביבה. בממוצע נגיע אליכם תוך פחות מ-30 דקות מרגע הקריאה.</p>
          </div>
        </li>
        <li class="feature-item">
          <span class="feature-num">03</span>
          <div class="feature-content">
            <h4>מחיר הוגן וקבוע מראש</h4>
            <p>אין הפתעות. תקבלו הצעת מחיר ברורה לפני שאנחנו מתחילים. ללא הוספות מיותרות.</p>
          </div>
        </li>
        <li class="feature-item">
          <span class="feature-num">04</span>
          <div class="feature-content">
            <h4>אחריות מלאה על כל עבודה</h4>
            <p>כל שירות שלנו מגיע עם אחריות. אם משהו לא עובד כמו שצריך — נחזור חינם לתקן.</p>
          </div>
        </li>
      </ul>
    </div>
  </div>
</section>

<!-- ===== BOOKING ===== -->
<section class="section booking" id="booking">
  <div class="section-inner">
    <div class="section-header">
      <div class="section-eyebrow">קביעת פגישה</div>
      <h2>הזמינו <span class="gold">תור מהיר</span></h2>
      <p class="section-sub">מלאו את הפרטים ונחזור אליכם תוך 10 דקות עם הצעת מחיר מדויקת</p>
    </div>

    <div class="booking-wrap">
      <div class="booking-progress" id="progress" style="--progress: 0%">
        <div class="step active" data-step="1">
          <div class="step-circle">1</div>
          <div class="step-label">שירות</div>
        </div>
        <div class="step" data-step="2">
          <div class="step-circle">2</div>
          <div class="step-label">פרטי הרכב</div>
        </div>
        <div class="step" data-step="3">
          <div class="step-circle">3</div>
          <div class="step-label">מועד ופרטים</div>
        </div>
        <div class="step" data-step="4">
          <div class="step-circle">4</div>
          <div class="step-label">סיכום</div>
        </div>
      </div>

      <form id="bookingForm" onsubmit="return false;">

        <!-- STEP 1: Service Type -->
        <div class="form-step active" data-step="1">
          <h3>איזה שירות תרצו?</h3>
          <p class="form-step-sub">בחרו את סוג השירות הנדרש</p>

          <div class="service-options">
            <div class="service-option">
              <input type="radio" name="service" id="srv1" value="פריצת רכב" required>
              <label for="srv1">
                <div class="service-option-icon">
                  <svg viewBox="0 0 24 24"><path d="M21 2l-2 2m-7.61 7.61a5.5 5.5 0 1 1-7.778 7.778 5.5 5.5 0 0 1 7.777-7.777zm0 0L15.5 7.5m0 0l3 3L22 7l-3-3m-3.5 3.5L19 4"/></svg>
                </div>
                <div class="service-option-text">
                  <div class="service-option-name">פריצת רכב</div>
                  <div class="service-option-price">החל מ-200 ₪</div>
                </div>
              </label>
            </div>

            <div class="service-option">
              <input type="radio" name="service" id="srv2" value="שכפול מפתח">
              <label for="srv2">
                <div class="service-option-icon">
                  <svg viewBox="0 0 24 24"><rect x="7" y="2" width="10" height="20" rx="3"/><path d="M11 6h2M10 10h4M10 13h4"/><circle cx="12" cy="17" r="1.5"/></svg>
                </div>
                <div class="service-option-text">
                  <div class="service-option-name">שכפול מפתח</div>
                  <div class="service-option-price">החל מ-350 ₪</div>
                </div>
              </label>
            </div>

            <div class="service-option">
              <input type="radio" name="service" id="srv3" value="תכנות אימובילייזר">
              <label for="srv3">
                <div class="service-option-icon">
                  <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><path d="M12 6v6l4 2"/></svg>
                </div>
                <div class="service-option-text">
                  <div class="service-option-name">תכנות אימובילייזר</div>
                  <div class="service-option-price">החל מ-450 ₪</div>
                </div>
              </label>
            </div>

            <div class="service-option">
              <input type="radio" name="service" id="srv4" value="תיקון מנעול">
              <label for="srv4">
                <div class="service-option-icon">
                  <svg viewBox="0 0 24 24"><path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"/></svg>
                </div>
                <div class="service-option-text">
                  <div class="service-option-name">תיקון מנעול</div>
                  <div class="service-option-price">החל מ-280 ₪</div>
                </div>
              </label>
            </div>

            <div class="service-option">
              <input type="radio" name="service" id="srv5" value="החלפת שלט/סוללה">
              <label for="srv5">
                <div class="service-option-icon">
                  <svg viewBox="0 0 24 24"><path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5"/></svg>
                </div>
                <div class="service-option-text">
                  <div class="service-option-name">החלפת שלט/סוללה</div>
                  <div class="service-option-price">החל מ-150 ₪</div>
                </div>
              </label>
            </div>

            <div class="service-option">
              <input type="radio" name="service" id="srv6" value="אחר">
              <label for="srv6">
                <div class="service-option-icon">
                  <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><path d="M9.09 9a3 3 0 0 1 5.83 1c0 2-3 3-3 3"/><path d="M12 17h.01"/></svg>
                </div>
                <div class="service-option-text">
                  <div class="service-option-name">משהו אחר</div>
                  <div class="service-option-price">נשמח להתייעץ</div>
                </div>
              </label>
            </div>
          </div>

          <div class="form-group full">
            <label class="form-label">תיאור הבעיה / מה קרה בדיוק?</label>
            <textarea class="form-textarea" name="description" placeholder="לדוגמה: 'הרכב נעול והמפתחות נשארו בפנים', 'איבדתי את המפתח ואני צריך מפתח חדש', 'השלט הפסיק להגיב'..."></textarea>
          </div>

          <div class="step-buttons">
            <span></span>
            <button type="button" class="btn-step btn-step-next" onclick="nextStep(1)">
              המשך
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M19 12H5M12 19l-7-7 7-7"/></svg>
            </button>
          </div>
        </div>

        <!-- STEP 2: Vehicle Details -->
        <div class="form-step" data-step="2">
          <h3>פרטי הרכב</h3>
          <p class="form-step-sub">המידע הזה עוזר לנו להגיע מוכנים עם הציוד הנכון</p>

          <div class="form-grid">
            <div class="form-group">
              <label class="form-label">יצרן הרכב <span class="req">*</span></label>
              <select class="form-select" name="make" required>
                <option value="">בחרו יצרן</option>
                <option>טויוטה</option>
                <option>היונדאי</option>
                <option>קיה</option>
                <option>מאזדה</option>
                <option>סקודה</option>
                <option>פולקסווגן</option>
                <option>אאודי</option>
                <option>BMW</option>
                <option>מרצדס</option>
                <option>פורד</option>
                <option>שברולט</option>
                <option>סוזוקי</option>
                <option>ניסאן</option>
                <option>הונדה</option>
                <option>סובארו</option>
                <option>מיצובישי</option>
                <option>רנו</option>
                <option>פיג'ו</option>
                <option>סיטרואן</option>
                <option>אופל</option>
                <option>סיאט</option>
                <option>וולוו</option>
                <option>טסלה</option>
                <option>BYD</option>
                <option>גילי</option>
                <option>צ'רי</option>
                <option>MG</option>
                <option>אחר</option>
              </select>
            </div>

            <div class="form-group">
              <label class="form-label">דגם <span class="req">*</span></label>
              <input type="text" class="form-input" name="model" placeholder="לדוגמה: קורולה, פולו, סיוויק" required>
            </div>

            <div class="form-group">
              <label class="form-label">שנת ייצור <span class="req">*</span></label>
              <select class="form-select" name="year" required>
                <option value="">בחרו שנה</option>
              </select>
            </div>

            <div class="form-group">
              <label class="form-label">מספר רישוי</label>
              <input type="text" class="form-input" name="plate" placeholder="000-00-000" maxlength="10">
            </div>

            <div class="form-group full">
              <label class="form-label">סוג מפתח</label>
              <select class="form-select" name="keyType">
                <option value="">בחרו סוג מפתח</option>
                <option>מפתח רגיל (ללא שלט)</option>
                <option>מפתח עם שלט מתקפל</option>
                <option>מפתח חכם (Keyless / Push to Start)</option>
                <option>שלט נפרד (Remote)</option>
                <option>לא יודע / לא בטוח</option>
              </select>
            </div>

            <div class="form-group full">
              <label class="form-label">העלאת תמונה של המפתח (אופציונלי)</label>
              <label for="keyImage" class="upload-zone" id="uploadZone">
                <div class="upload-icon">
                  <svg viewBox="0 0 24 24"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4M17 8l-5-5-5 5M12 3v12"/></svg>
                </div>
                <div class="upload-text">לחצו או גררו תמונה לכאן</div>
                <div class="upload-hint">PNG, JPG עד 10MB</div>
                <div class="upload-preview" id="uploadPreview"></div>
              </label>
              <input type="file" id="keyImage" name="keyImage" accept="image/*" onchange="handleFileUpload(this)">
            </div>

            <div class="form-group full">
              <label class="form-label">העלאת תמונה של רישיון נהיגה (לאימות בעלות)</label>
              <label for="licenseImage" class="upload-zone" id="licenseZone">
                <div class="upload-icon">
                  <svg viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="16" rx="2"/><path d="M3 10h18M8 14h2M8 17h6"/></svg>
                </div>
                <div class="upload-text">העלאת רישיון נהיגה</div>
                <div class="upload-hint">חיוני עבור שכפול / תכנות מפתח</div>
                <div class="upload-preview" id="licensePreview"></div>
              </label>
              <input type="file" id="licenseImage" name="licenseImage" accept="image/*" onchange="handleFileUpload(this, 'licenseZone', 'licensePreview')">
            </div>
          </div>

          <div class="step-buttons">
            <button type="button" class="btn-step btn-step-prev" onclick="prevStep(2)">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
              חזרה
            </button>
            <button type="button" class="btn-step btn-step-next" onclick="nextStep(2)">
              המשך
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M19 12H5M12 19l-7-7 7-7"/></svg>
            </button>
          </div>
        </div>

        <!-- STEP 3: Schedule + Contact -->
        <div class="form-step" data-step="3">
          <h3>מתי נוח לכם?</h3>
          <p class="form-step-sub">בחרו את דחיפות השירות והמיקום שלכם</p>

          <div class="form-group full">
            <label class="form-label">דחיפות <span class="req">*</span></label>
            <div class="urgency-options">
              <div class="urgency-option">
                <input type="radio" name="urgency" id="urg1" value="חירום מיידי" required>
                <label for="urg1">
                  <div class="ico">🚨</div>
                  <div class="name">חירום מיידי</div>
                  <div class="hint">תוך שעה</div>
                </label>
              </div>
              <div class="urgency-option">
                <input type="radio" name="urgency" id="urg2" value="היום">
                <label for="urg2">
                  <div class="ico">⚡</div>
                  <div class="name">היום</div>
                  <div class="hint">במהלך היום</div>
                </label>
              </div>
              <div class="urgency-option">
                <input type="radio" name="urgency" id="urg3" value="גמיש">
                <label for="urg3">
                  <div class="ico">📅</div>
                  <div class="name">גמיש</div>
                  <div class="hint">בימים הקרובים</div>
                </label>
              </div>
            </div>
          </div>

          <div class="form-grid">
            <div class="form-group">
              <label class="form-label">תאריך מועדף</label>
              <input type="date" class="form-input" name="date">
            </div>

            <div class="form-group">
              <label class="form-label">שעה מועדפת</label>
              <select class="form-select" name="time">
                <option value="">בחרו שעה</option>
                <option>בוקר (8:00-12:00)</option>
                <option>צהריים (12:00-16:00)</option>
                <option>אחר הצהריים (16:00-20:00)</option>
                <option>ערב (20:00-23:00)</option>
                <option>לילה (23:00-8:00)</option>
              </select>
            </div>

            <div class="form-group">
              <label class="form-label">שם מלא <span class="req">*</span></label>
              <input type="text" class="form-input" name="name" placeholder="ישראל ישראלי" required>
            </div>

            <div class="form-group">
              <label class="form-label">טלפון <span class="req">*</span></label>
              <input type="tel" class="form-input" name="phone" placeholder="050-1234567" required>
            </div>

            <div class="form-group full">
              <label class="form-label">כתובת / מיקום <span class="req">*</span></label>
              <input type="text" class="form-input" name="address" placeholder="רחוב, מספר, עיר (למשל: דרך העצמאות 12, חיפה)" required>
            </div>

            <div class="form-group full">
              <label class="form-label">הערות נוספות</label>
              <textarea class="form-textarea" name="notes" placeholder="פרטים נוספים שכדאי שנדע: חניון תת קרקעי, צריך לעלות במדרגות, יש בעיה ספציפית..."></textarea>
            </div>
          </div>

          <div class="step-buttons">
            <button type="button" class="btn-step btn-step-prev" onclick="prevStep(3)">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
              חזרה
            </button>
            <button type="button" class="btn-step btn-step-next" onclick="nextStep(3)">
              המשך לסיכום
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M19 12H5M12 19l-7-7 7-7"/></svg>
            </button>
          </div>
        </div>

        <!-- STEP 4: Summary -->
        <div class="form-step" data-step="4">
          <h3>סיכום הזמנה</h3>
          <p class="form-step-sub">בדקו את הפרטים — ושלחו!</p>

          <div id="summary" style="background: rgba(5, 13, 26, 0.5); border: 1px solid rgba(201, 169, 97, 0.2); border-radius: 12px; padding: 25px; margin-bottom: 30px;"></div>

          <div style="background: rgba(201, 169, 97, 0.08); border-right: 3px solid var(--gold); padding: 18px 22px; border-radius: 8px; margin-bottom: 25px;">
            <div style="color: var(--gold); font-size: 13px; letter-spacing: 2px; margin-bottom: 6px;">💡 מה הלאה?</div>
            <div style="color: var(--text-soft); font-size: 14px; line-height: 1.7;">לאחר השליחה, נחזור אליכם תוך 10 דקות בוואטסאפ או בטלפון עם הצעת מחיר מדויקת וזמן הגעה משוער.</div>
          </div>

          <div class="step-buttons">
            <button type="button" class="btn-step btn-step-prev" onclick="prevStep(4)">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
              חזרה
            </button>
            <button type="button" class="btn-step btn-step-next" onclick="submitForm()">
              שלחו בוואטסאפ
              <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor"><path d="M.057 24l1.687-6.163c-1.041-1.804-1.588-3.849-1.587-5.946.003-6.556 5.338-11.891 11.893-11.891 3.181.001 6.167 1.24 8.413 3.488 2.245 2.248 3.481 5.236 3.48 8.414-.003 6.557-5.338 11.892-11.893 11.892-1.99-.001-3.951-.5-5.688-1.448L.057 24z"/></svg>
            </button>
          </div>
        </div>

        <!-- SUCCESS -->
        <div class="form-success" id="formSuccess">
          <div class="success-icon">
            <svg viewBox="0 0 24 24"><path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"/><path d="M22 4L12 14.01l-3-3"/></svg>
          </div>
          <h3>הפרטים שלכם נשלחו!</h3>
          <p>פתחנו עבורכם הודעת וואטסאפ עם כל הפרטים.<br>פשוט שלחו אותה — ונחזור אליכם תוך 10 דקות!</p>
          <a href="#booking" onclick="resetForm()" class="btn-primary" style="margin-top: 20px;">
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M3 12a9 9 0 0 1 9-9 9.75 9.75 0 0 1 6.74 2.74L21 8"/><path d="M21 3v5h-5"/></svg>
            הזמינו שירות נוסף
          </a>
        </div>
      </form>
    </div>
  </div>
</section>

<!-- ===== TESTIMONIALS ===== -->
<section class="section" id="testimonials">
  <div class="section-inner">
    <div class="section-header">
      <div class="section-eyebrow">המלצות לקוחות</div>
      <h2>הם כבר היו <span class="gold">מרוצים</span> — עכשיו תורכם</h2>
    </div>

    <div class="testimonials-grid">
      <div class="testimonial">
        <div class="testimonial-quote">"</div>
        <div class="stars">
          <span class="star">★</span><span class="star">★</span><span class="star">★</span><span class="star">★</span><span class="star">★</span>
        </div>
        <p class="testimonial-text">הגעתי הביתה ב-2 בלילה וגיליתי שהמפתחות שלי בפנים הרכב הנעול. התקשרתי — תוך 25 דקות הוא הגיע, פתח את הרכב במקצועיות מלאה, ועוד נתן לי טיפים איך להימנע מזה בעתיד.</p>
        <div class="testimonial-author">
          <div class="author-avatar">ר</div>
          <div>
            <div class="author-name">רבקה ל.</div>
            <div class="author-loc">קריית ביאליק</div>
          </div>
        </div>
      </div>

      <div class="testimonial">
        <div class="testimonial-quote">"</div>
        <div class="stars">
          <span class="star">★</span><span class="star">★</span><span class="star">★</span><span class="star">★</span><span class="star">★</span>
        </div>
        <p class="testimonial-text">איבדתי מפתח של פולקסווגן פולו 2019 — חשבתי שאני הולך לשלם 1500 ש"ח במוסך הרשמי. הוא הגיע, תכנת מפתח חדש במקום, וגבה הרבה פחות. ממליץ בחום!</p>
        <div class="testimonial-author">
          <div class="author-avatar">י</div>
          <div>
            <div class="author-name">יוסי כ.</div>
            <div class="author-loc">חיפה, נווה שאנן</div>
          </div>
        </div>
      </div>

      <div class="testimonial">
        <div class="testimonial-quote">"</div>
        <div class="stars">
          <span class="star">★</span><span class="star">★</span><span class="star">★</span><span class="star">★</span><span class="star">★</span>
        </div>
        <p class="testimonial-text">שירות מהיר, אדיב, ומחיר הגון. השלט של הקיה שלי הפסיק להגיב — תוך 20 דקות הכל היה תקין. גם הסביר לי בסבלנות מה הייתה הבעיה. אמן בעבודה שלו.</p>
        <div class="testimonial-author">
          <div class="author-avatar">מ</div>
          <div>
            <div class="author-name">מאיה ב.</div>
            <div class="author-loc">קריית מוצקין</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ===== FAQ ===== -->
<section class="section" id="faq">
  <div class="section-inner">
    <div class="section-header">
      <div class="section-eyebrow">שאלות נפוצות</div>
      <h2>הכל מה שרציתם <span class="gold">לדעת</span></h2>
    </div>

    <div class="faq">
      <div class="faq-item">
        <div class="faq-q" onclick="toggleFaq(this)">
          <span>כמה זמן לוקח לפרוץ רכב נעול?</span>
          <div class="faq-q-icon"></div>
        </div>
        <div class="faq-a">
          <div class="faq-a-inner">בדרך כלל בין 5 ל-15 דקות, תלוי בסוג הרכב והמנעול. אנחנו עובדים עם כלים מקצועיים שלא גורמים שום נזק לרכב — לא לדלת, לא לחלון ולא למנעול.</div>
        </div>
      </div>

      <div class="faq-item">
        <div class="faq-q" onclick="toggleFaq(this)">
          <span>האם אתם עובדים עם כל סוגי הרכב?</span>
          <div class="faq-q-icon"></div>
        </div>
        <div class="faq-a">
          <div class="faq-a-inner">כן! אנחנו עובדים עם כל היצרנים — יפניים (טויוטה, מאזדה, הונדה, ניסאן), אירופאיים (פולקסווגן, אאודי, BMW, מרצדס, סקודה), אמריקאיים (פורד, שברולט), קוריאניים (היונדאי, קיה), וגם רכבי פרימיום וחשמליים (טסלה, BYD).</div>
        </div>
      </div>

      <div class="faq-item">
        <div class="faq-q" onclick="toggleFaq(this)">
          <span>האם דרוש רישיון נהיגה לשכפול מפתח?</span>
          <div class="faq-q-icon"></div>
        </div>
        <div class="faq-a">
          <div class="faq-a-inner">כן. עבור שכפול מפתח, תכנות אימובילייזר או הכנת מפתח חדש — נדרש רישיון נהיגה תקף וגם רישיון רכב לאימות בעלות. זה לטובת הביטחון שלכם.</div>
        </div>
      </div>

      <div class="faq-item">
        <div class="faq-q" onclick="toggleFaq(this)">
          <span>כמה זמן לוקח להגיע אליי?</span>
          <div class="faq-q-icon"></div>
        </div>
        <div class="faq-a">
          <div class="faq-a-inner">בממוצע פחות מ-30 דקות בכל אזור חיפה והקריות. בשעות עומס או באזורים מרוחקים (נשר, טירת הכרמל) — עד 45 דקות. בשעות הלילה ההגעה לרוב מהירה יותר.</div>
        </div>
      </div>

      <div class="faq-item">
        <div class="faq-q" onclick="toggleFaq(this)">
          <span>אם איבדתי את המפתח לגמרי — אפשר לעשות חדש?</span>
          <div class="faq-q-icon"></div>
        </div>
        <div class="faq-a">
          <div class="faq-a-inner">בהחלט. נכין מפתח חדש מאפס: נחתוך לפי המנעולים, נתכנת אותו לאימובילייזר של הרכב, ונבטל את המפתח האבוד מהמערכת לאבטחת הרכב שלכם. כל זה במקום, ללא צורך להגיע למוסך הרשמי.</div>
        </div>
      </div>

      <div class="faq-item">
        <div class="faq-q" onclick="toggleFaq(this)">
          <span>איך אני יודע שהמחיר הוגן?</span>
          <div class="faq-q-icon"></div>
        </div>
        <div class="faq-a">
          <div class="faq-a-inner">לפני שמתחילים — אנחנו אומרים לכם בדיוק כמה זה יעלה. המחירים שלנו קבועים ובלי הפתעות, גם בלילה. במחיר משולמת על השירות (פתיחה/שכפול/תכנות), העלות תוספת חירום (אם רלוונטי), ועלות חלקים אם נדרשים.</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ===== CONTACT ===== -->
<section class="section contact" id="contact">
  <div class="section-inner">
    <div class="contact-grid">
      <div class="contact-info">
        <div class="section-eyebrow" style="margin-bottom: 20px;">צרו קשר</div>
        <h2>נשמח <span class="gold">לעזור</span></h2>
        <p class="section-sub" style="margin: 20px 0 0 auto; max-width: none;">בכל שאלה, התייעצות או חירום — אנחנו זמינים</p>

        <div class="contact-cards">
          <a href="tel:+972508787589" class="contact-card">
            <div class="contact-card-icon">
              <svg viewBox="0 0 24 24"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"/></svg>
            </div>
            <div>
              <div class="contact-card-label">טלפון</div>
              <div class="contact-card-value">050-8787-589</div>
            </div>
          </a>

          <a href="https://wa.me/972508787589" target="_blank" class="contact-card">
            <div class="contact-card-icon">
              <svg viewBox="0 0 24 24" fill="currentColor" stroke="none"><path d="M.057 24l1.687-6.163c-1.041-1.804-1.588-3.849-1.587-5.946.003-6.556 5.338-11.891 11.893-11.891 3.181.001 6.167 1.24 8.413 3.488 2.245 2.248 3.481 5.236 3.48 8.414-.003 6.557-5.338 11.892-11.893 11.892-1.99-.001-3.951-.5-5.688-1.448L.057 24z"/></svg>
            </div>
            <div>
              <div class="contact-card-label">וואטסאפ</div>
              <div class="contact-card-value">050-8787-589</div>
            </div>
          </a>

          <a href="#" class="contact-card">
            <div class="contact-card-icon">
              <svg viewBox="0 0 24 24"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg>
            </div>
            <div>
              <div class="contact-card-label">איזור שירות</div>
              <div class="contact-card-value">חיפה, קריות, נשר, טירת הכרמל</div>
            </div>
          </a>
        </div>
      </div>

      <div class="contact-hours">
        <div class="hours-badge">
          <div class="hours-dot"></div>
          ONLINE NOW · זמינים עכשיו
        </div>
        <h3 class="hours-title">24 שעות.<br>7 ימים בשבוע.</h3>
        <p class="hours-text">לא משנה אם זה 3 לפנות בוקר או חג. נתקעתם? התקשרתם? אנחנו על הדרך אליכם.</p>
        
        <div class="hours-divider"></div>
        
        <div class="coverage-areas">
          <div class="coverage-title">אזורי שירות</div>
          <div class="coverage-tags">
            <span class="coverage-tag">חיפה</span>
            <span class="coverage-tag">קריית ביאליק</span>
            <span class="coverage-tag">קריית מוצקין</span>
            <span class="coverage-tag">קריית ים</span>
            <span class="coverage-tag">קריית אתא</span>
            <span class="coverage-tag">קריית חיים</span>
            <span class="coverage-tag">נשר</span>
            <span class="coverage-tag">טירת הכרמל</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ===== FOOTER ===== -->
<footer class="footer">
  <div class="footer-logo">
    <div class="logo-mark">
      <div class="logo-key"></div>
    </div>
    <div class="logo-text">
      מפתח הצפון
      <span>AUTOMOTIVE LOCKSMITH</span>
    </div>
  </div>
  <div class="footer-divider"></div>
  <p>© 2026 מפתח הצפון · מנעולן רכב חיפה והקריות · כל הזכויות שמורות</p>
  <p style="margin-top: 8px;">SMART KEY · IMMOBILIZER · 24/7 · עיצוב באהבה ❤</p>
</footer>

<!-- ===== Floating WhatsApp ===== -->
<a href="https://wa.me/972508787589?text=שלום, אני זקוק לעזרה דחופה" target="_blank" class="wa-float">
  <svg viewBox="0 0 24 24"><path d="M.057 24l1.687-6.163c-1.041-1.804-1.588-3.849-1.587-5.946.003-6.556 5.338-11.891 11.893-11.891 3.181.001 6.167 1.24 8.413 3.488 2.245 2.248 3.481 5.236 3.48 8.414-.003 6.557-5.338 11.892-11.893 11.892-1.99-.001-3.951-.5-5.688-1.448L.057 24zm6.597-3.807c1.676.995 3.276 1.591 5.392 1.592 5.448 0 9.886-4.434 9.889-9.885.002-5.462-4.415-9.89-9.881-9.892-5.452 0-9.887 4.434-9.889 9.884-.001 2.225.651 3.891 1.746 5.634l-.999 3.648 3.742-.981zm11.387-5.464c-.074-.124-.272-.198-.57-.347-.297-.149-1.758-.868-2.031-.967-.272-.099-.47-.149-.669.149-.198.297-.768.967-.941 1.165-.173.198-.347.223-.644.074-.297-.149-1.255-.462-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.297-.347.446-.521.151-.172.2-.296.3-.495.099-.198.05-.372-.025-.521-.075-.148-.669-1.611-.916-2.206-.242-.579-.487-.501-.669-.51l-.57-.01c-.198 0-.52.074-.792.372s-1.04 1.016-1.04 2.479 1.065 2.876 1.213 3.074c.149.198 2.095 3.2 5.076 4.487.709.306 1.263.489 1.694.626.712.226 1.36.194 1.872.118.571-.085 1.758-.719 2.006-1.413.248-.695.248-1.29.173-1.414z"/></svg>
  <span class="wa-tooltip">צריכים עזרה? כתבו לנו!</span>
</a>

<script>
// ===== Year dropdown =====
const yearSelect = document.querySelector('select[name="year"]');
const currentYear = new Date().getFullYear();
for (let y = currentYear + 1; y >= 1990; y--) {
  const opt = document.createElement('option');
  opt.value = y;
  opt.textContent = y;
  yearSelect.appendChild(opt);
}

// ===== Multi-step form =====
let currentStep = 1;
const totalSteps = 4;

function updateProgress() {
  const progress = ((currentStep - 1) / (totalSteps - 1)) * 100;
  document.getElementById('progress').style.setProperty('--progress', progress + '%');
  
  document.querySelectorAll('.step').forEach((s, i) => {
    s.classList.remove('active', 'done');
    if (i + 1 < currentStep) s.classList.add('done');
    if (i + 1 === currentStep) s.classList.add('active');
  });
}

function showStep(n) {
  document.querySelectorAll('.form-step').forEach(s => s.classList.remove('active'));
  document.querySelector(`.form-step[data-step="${n}"]`).classList.add('active');
  currentStep = n;
  updateProgress();
  document.getElementById('booking').scrollIntoView({ behavior: 'smooth', block: 'start' });
}

function validateStep(step) {
  const formStep = document.querySelector(`.form-step[data-step="${step}"]`);
  const required = formStep.querySelectorAll('[required]');
  let valid = true;
  
  required.forEach(field => {
    if (field.type === 'radio') {
      const name = field.name;
      const checked = formStep.querySelector(`input[name="${name}"]:checked`);
      if (!checked) {
        valid = false;
        const firstRadio = formStep.querySelector(`input[name="${name}"]`);
        const labels = formStep.querySelectorAll(`input[name="${name}"] + label`);
        labels.forEach(l => l.style.borderColor = '#ff6b6b');
        setTimeout(() => {
          labels.forEach(l => l.style.borderColor = '');
        }, 2000);
      }
    } else if (!field.value.trim()) {
      valid = false;
      field.style.borderColor = '#ff6b6b';
      setTimeout(() => field.style.borderColor = '', 2000);
    }
  });
  
  return valid;
}

function nextStep(from) {
  if (!validateStep(from)) {
    showError('אנא מלאו את כל השדות הנדרשים');
    return;
  }
  if (from === 3) buildSummary();
  showStep(from + 1);
}

function prevStep(from) {
  showStep(from - 1);
}

// ===== File upload =====
function handleFileUpload(input, zoneId = 'uploadZone', previewId = 'uploadPreview') {
  const file = input.files[0];
  if (!file) return;
  
  const zone = document.getElementById(zoneId);
  const preview = document.getElementById(previewId);
  
  if (file.size > 10 * 1024 * 1024) {
    showError('הקובץ גדול מ-10MB. אנא העלו קובץ קטן יותר.');
    input.value = '';
    return;
  }
  
  zone.classList.add('has-file');
  preview.innerHTML = `✓ ${file.name} (${(file.size / 1024).toFixed(0)} KB)`;
}

// ===== Build summary =====
function buildSummary() {
  const form = document.getElementById('bookingForm');
  const data = new FormData(form);
  const summary = document.getElementById('summary');
  
  const fields = [
    { label: 'שירות נדרש', value: data.get('service') },
    { label: 'תיאור הבעיה', value: data.get('description') },
    { label: 'יצרן', value: data.get('make') },
    { label: 'דגם', value: data.get('model') },
    { label: 'שנת ייצור', value: data.get('year') },
    { label: 'מספר רישוי', value: data.get('plate') },
    { label: 'סוג מפתח', value: data.get('keyType') },
    { label: 'תמונת מפתח', value: document.getElementById('keyImage').files[0]?.name },
    { label: 'תמונת רישיון', value: document.getElementById('licenseImage').files[0]?.name },
    { label: 'דחיפות', value: data.get('urgency') },
    { label: 'תאריך מועדף', value: data.get('date') },
    { label: 'שעה מועדפת', value: data.get('time') },
    { label: 'שם מלא', value: data.get('name') },
    { label: 'טלפון', value: data.get('phone') },
    { label: 'כתובת', value: data.get('address') },
    { label: 'הערות', value: data.get('notes') }
  ];
  
  let html = '<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 14px;">';
  fields.forEach(f => {
    if (!f.value) return;
    html += `
      <div style="padding: 12px 14px; background: rgba(15, 37, 64, 0.5); border-radius: 8px;">
        <div style="font-size: 11px; color: var(--gold); letter-spacing: 1px; margin-bottom: 4px;">${f.label}</div>
        <div style="color: var(--white); font-size: 14px; font-weight: 500;">${f.value}</div>
      </div>
    `;
  });
  html += '</div>';
  
  summary.innerHTML = html;
}

// ===== Submit to WhatsApp =====
function submitForm() {
  const form = document.getElementById('bookingForm');
  const data = new FormData(form);
  
  let msg = `*🔑 בקשה חדשה - מפתח הצפון*\n\n`;
  msg += `*🛠️ שירות:* ${data.get('service') || '-'}\n`;
  if (data.get('description')) msg += `*📝 תיאור:* ${data.get('description')}\n`;
  msg += `\n*🚗 פרטי הרכב:*\n`;
  msg += `▪ יצרן: ${data.get('make') || '-'}\n`;
  msg += `▪ דגם: ${data.get('model') || '-'}\n`;
  msg += `▪ שנה: ${data.get('year') || '-'}\n`;
  if (data.get('plate')) msg += `▪ מספר רישוי: ${data.get('plate')}\n`;
  if (data.get('keyType')) msg += `▪ סוג מפתח: ${data.get('keyType')}\n`;
  
  const keyImg = document.getElementById('keyImage').files[0];
  const licImg = document.getElementById('licenseImage').files[0];
  if (keyImg) msg += `▪ תמונת מפתח: ✓ מצורפת\n`;
  if (licImg) msg += `▪ רישיון נהיגה: ✓ מצורף\n`;
  
  msg += `\n*⏰ מועד:*\n`;
  msg += `▪ דחיפות: ${data.get('urgency') || '-'}\n`;
  if (data.get('date')) msg += `▪ תאריך: ${data.get('date')}\n`;
  if (data.get('time')) msg += `▪ שעה: ${data.get('time')}\n`;
  
  msg += `\n*👤 פרטי קשר:*\n`;
  msg += `▪ שם: ${data.get('name') || '-'}\n`;
  msg += `▪ טלפון: ${data.get('phone') || '-'}\n`;
  msg += `▪ כתובת: ${data.get('address') || '-'}\n`;
  if (data.get('notes')) msg += `\n*💬 הערות:*\n${data.get('notes')}\n`;
  
  if (keyImg || licImg) {
    msg += `\n_אצרף תמונות בהודעה הבאה_`;
  }
  
  const url = `https://wa.me/972508787589?text=${encodeURIComponent(msg)}`;
  window.open(url, '_blank');
  
  // Show success
  document.querySelectorAll('.form-step').forEach(s => s.classList.remove('active'));
  document.getElementById('formSuccess').classList.add('show');
}

function resetForm() {
  document.getElementById('bookingForm').reset();
  document.getElementById('formSuccess').classList.remove('show');
  document.querySelectorAll('.upload-zone').forEach(z => z.classList.remove('has-file'));
  showStep(1);
}

// ===== FAQ =====
function toggleFaq(el) {
  const item = el.parentElement;
  item.classList.toggle('open');
}

// ===== Error notification =====
function showError(msg) {
  const note = document.createElement('div');
  note.style.cssText = `
    position: fixed;
    top: 100px;
    right: 20px;
    background: linear-gradient(135deg, #ff6b6b, #ee5a52);
    color: white;
    padding: 16px 24px;
    border-radius: 12px;
    font-weight: 500;
    z-index: 999;
    box-shadow: 0 10px 30px rgba(255, 107, 107, 0.3);
    animation: slideIn 0.3s;
  `;
  note.textContent = msg;
  document.body.appendChild(note);
  setTimeout(() => note.remove(), 3000);
}

// Add slideIn animation
const style = document.createElement('style');
style.textContent = `
  @keyframes slideIn {
    from { transform: translateX(100%); opacity: 0; }
    to { transform: translateX(0); opacity: 1; }
  }
`;
document.head.appendChild(style);

// ===== Mobile menu =====
function toggleMobileMenu() {
  const links = document.querySelector('.nav-links');
  if (links.style.display === 'flex') {
    links.style.display = 'none';
  } else {
    links.style.display = 'flex';
    links.style.cssText = `
      display: flex;
      position: absolute;
      top: 100%;
      right: 0;
      left: 0;
      background: var(--navy-darkest);
      flex-direction: column;
      padding: 30px;
      gap: 20px;
      border-bottom: 1px solid rgba(201, 169, 97, 0.2);
    `;
  }
}

// ===== Nav scroll effect =====
window.addEventListener('scroll', () => {
  const nav = document.querySelector('.nav');
  if (window.scrollY > 50) {
    nav.style.padding = '12px 50px';
    nav.style.background = 'rgba(5, 13, 26, 0.95)';
  } else {
    nav.style.padding = '20px 50px';
    nav.style.background = 'rgba(5, 13, 26, 0.85)';
  }
});

// ===== Smooth scroll for nav links =====
document.querySelectorAll('.nav-links a').forEach(link => {
  link.addEventListener('click', (e) => {
    const href = link.getAttribute('href');
    if (href.startsWith('#')) {
      e.preventDefault();
      const target = document.querySelector(href);
      if (target) target.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }
    // Close mobile menu
    if (window.innerWidth <= 720) {
      document.querySelector('.nav-links').style.display = 'none';
    }
  });
});

// ===== Drag and drop for upload =====
document.querySelectorAll('.upload-zone').forEach(zone => {
  zone.addEventListener('dragover', e => {
    e.preventDefault();
    zone.style.borderColor = 'var(--gold)';
  });
  zone.addEventListener('dragleave', () => {
    zone.style.borderColor = '';
  });
  zone.addEventListener('drop', e => {
    e.preventDefault();
    zone.style.borderColor = '';
    const input = zone.parentElement.querySelector('input[type="file"]');
    if (input && e.dataTransfer.files.length) {
      input.files = e.dataTransfer.files;
      handleFileUpload(input, zone.id, zone.querySelector('.upload-preview').id);
    }
  });
});
</script>

</body>
</html>
