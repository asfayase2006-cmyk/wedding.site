# wedding.site
This site showcases simple yet elegant designs for wedding parties, including RSVP options and gallery features.
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Our Wedding | Save the Date</title>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;700&family=Great+Vibes&family=Montserrat:wght@300;400&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary: #b8926a; /* Luxury Gold */
            --bg-light: #fdfdfd;
            --text-dark: #333333;
        }

        body {
            margin: 0;
            font-family: 'Montserrat', sans-serif;
            background-color: var(--bg-light);
            color: var(--text-dark);
            scroll-behavior: smooth;
        }

        /* Hero Section */
        header {
            height: 100vh;
            background: linear-gradient(rgba(0,0,0,0.3), rgba(0,0,0,0.3)), 
                        url('https://images.unsplash.com/photo-1511285560929-80b456fea0bc?auto=format&fit=crop&q=80&w=2000') no-repeat center center/cover;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            color: white;
            text-align: center;
        }

        h1 { font-family: 'Great Vibes', cursive; font-size: 6rem; margin: 10px 0; }
        .subtitle { font-family: 'Cinzel', serif; font-size: 1.2rem; letter-spacing: 5px; text-transform: uppercase; }

        /* Standard Section */
        section { padding: 100px 20px; text-align: center; max-width: 1100px; margin: auto; }
        h2 { font-family: 'Cinzel', serif; color: var(--primary); font-size: 2.2rem; margin-bottom: 40px; }

        /* Details Grid */
        .details-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 40px; }
        .detail-item h3 { font-family: 'Cinzel', serif; font-size: 1.1rem; border-bottom: 1px solid var(--primary); display: inline-block; padding-bottom: 5px; }

        /* Gallery */
        .gallery { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 20px; }
        .gallery img { width: 100%; height: 350px; object-fit: cover; border-radius: 4px; transition: transform 0.4s ease; }
        .gallery img:hover { transform: translateY(-10px); }

        /* RSVP Form */
        .rsvp-container {
            max-width: 600px;
            margin: 0 auto;
            background: white;
            padding: 50px;
            border: 1px dashed var(--primary);
