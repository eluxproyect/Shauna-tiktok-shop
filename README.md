# Shauna-tiktok-shop
Official landing page for Shauna Wild’s TikTok Shop. Showcasing exclusive products, collections, and brand aesthetics.


<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Shauna Wild · TikTok Shop</title>
  <meta name="description" content="Official TikTok Shop of Shauna Wild. Discover exclusive products and collections." />
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }body {
  font-family: 'Poppins', sans-serif;
  background: radial-gradient(circle at top, #6b4eff, #1b0f2e 70%);
  color: #ffffff;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
}

.container {
  max-width: 1100px;
  width: 100%;
  padding: 40px 20px;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 40px;
  align-items: center;
}

@media (max-width: 900px) {
  .container {
    grid-template-columns: 1fr;
    text-align: center;
  }
}

.brand h1 {
  font-size: 3rem;
  font-weight: 700;
  line-height: 1.1;
  margin-bottom: 15px;
  text-shadow: 0 0 20px rgba(160,120,255,0.6);
}

.brand span {
  color: #c9b6ff;
}

.brand p {
  font-size: 1.1rem;
  opacity: 0.9;
  margin-bottom: 30px;
}

.cta {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  background: linear-gradient(135deg, #7b5cff, #ff7ad9);
  color: white;
  padding: 16px 36px;
  border-radius: 40px;
  font-size: 1.1rem;
  font-weight: 600;
  text-decoration: none;
  box-shadow: 0 10px 30px rgba(255,122,217,0.35);
  transition: transform .2s ease, box-shadow .2s ease;
}

.cta:hover {
  transform: translateY(-2px) scale(1.02);
  box-shadow: 0 15px 40px rgba(255,122,217,0.5);
}

.note {
  margin-top: 14px;
  font-size: 0.85rem;
  opacity: 0.7;
}

.visual {
  position: relative;
  display: flex;
  justify-content: center;
  align-items: center;
}

.card {
  background: linear-gradient(160deg, rgba(255,255,255,0.15), rgba(255,255,255,0.05));
  border: 1px solid rgba(255,255,255,0.2);
  backdrop-filter: blur(14px);
  border-radius: 28px;
  padding: 30px;
  width: 100%;
  max-width: 420px;
  box-shadow: 0 30px 80px rgba(0,0,0,0.4);
  text-align: center;
}

.badge {
  display: inline-block;
  background: rgba(255,255,255,0.15);
  padding: 6px 14px;
  border-radius: 20px;
  font-size: 0.85rem;
  margin-bottom: 14px;
}

.card h2 {
  font-size: 1.8rem;
  margin-bottom: 10px;
}

.icons {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
  margin-top: 25px;
}

.icon {
  background: rgba(255,255,255,0.12);
  border-radius: 18px;
  padding: 18px 10px;
  font