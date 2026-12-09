# Ex08 CAMU Schedule using Bootstrap
## Date:5-12-2026
## Ref No:26019228

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
~~~
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Bootstrap Website</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css" rel="stylesheet">
    <style>
        .site-navbar {
            min-height: 72px;
            background-color: #fff;
            border-bottom: 1px solid #f1f1f1;
        }

        .site-navbar .nav-link {
            color: #252525;
            font-size: 15px;
            font-weight: 600;
            padding: 0.55rem 0.75rem;
        }

        .site-navbar .nav-link:hover {
            color: #ea4c89;
        }

        .sign-in-link {
            margin-left: 0.25rem;
        }

        .sign-up-button {
            border-radius: 999px;
            padding: 0.65rem 1.15rem;
            background: #252525;
            border: 1px solid #252525;
            color: #fff !important;
        }

        .sign-up-button:hover {
            background: #3d3d3d;
            border-color: #3d3d3d;
            color: #fff !important;
        }

        @media (min-width: 992px) {
            .site-navbar .navbar-nav {
                gap: 0.15rem;
            }
        }

        .hero {
            padding: clamp(4rem, 10vw, 8rem) 1rem;
            background: #f8f7ff;
            text-align: center;
        }

        .hero h1 {
            max-width: 760px;
            margin: 0 auto 1rem;
            color: #252525;
            font-size: clamp(2.5rem, 6vw, 4.5rem);
            font-weight: 700;
            letter-spacing: -0.05em;
            line-height: 1.05;
        }

        .hero p {
            margin-bottom: 2rem;
            color: #666;
            font-size: 1.1rem;
        }

        .search-form {
            max-width: 620px;
            margin: 0 auto;
            padding: 0.45rem;
            border: 1px solid #e8e6ed;
            border-radius: 999px;
            background: #fff;
            box-shadow: 0 8px 30px rgb(37 37 37 / 8%);
        }

        .search-form .form-control {
            min-width: 0;
            padding-left: 1.25rem;
            border: 0;
            border-radius: 999px;
            box-shadow: none;
        }

        .search-button {
            flex-shrink: 0;
            padding: 0.75rem 1.4rem;
            border: 0;
            border-radius: 999px;
            background: #ea4c89;
            color: #fff;
            font-weight: 600;
        }

        .search-button:hover {
            background: #d83a78;
            color: #fff;
        }

        .explore-button {
            margin-top: 1.25rem;
            padding: 0.75rem 1.5rem;
            border-radius: 999px;
            background: #252525;
            color: #fff;
            font-weight: 600;
        }

        .explore-button:hover {
            background: #3d3d3d;
            color: #fff;
        }

        .shots-section {
            padding: 3.5rem 0 5rem;
        }

        .shot-thumbnail {
            display: grid;
            aspect-ratio: 4 / 3;
            place-items: center;
            overflow: hidden;
            border-radius: 12px;
        }

        .shot-thumbnail span {
            display: grid;
            width: 42%;
            aspect-ratio: 1;
            place-items: center;
            border: 1px solid rgb(255 255 255 / 55%);
            border-radius: 28% 72% 61% 39% / 40% 42% 58% 60%;
            background: rgb(255 255 255 / 26%);
            color: #fff;
            font-size: clamp(1.25rem, 3vw, 2.5rem);
            font-weight: 700;
            backdrop-filter: blur(4px);
        }

        .shot-thumbnail--coral {
            background: linear-gradient(135deg, #ffb199, #ff0844);
        }

        .shot-thumbnail--blue {
            background: linear-gradient(135deg, #89f7fe, #1d5bc7);
        }

        .shot-thumbnail--purple {
            background: linear-gradient(135deg, #c471f5, #fa71cd);
        }

        .shot-thumbnail--green {
            background: linear-gradient(135deg, #d4fc79, #2a9d8f);
        }

        .shot-thumbnail--gold {
            background: linear-gradient(135deg, #f6d365, #fda085);
        }

        .shot-thumbnail--dark {
            background: linear-gradient(135deg, #434343, #111);
        }

        .shot-card h3 {
            margin: 0.85rem 0 0;
            color: #252525;
            font-size: 1rem;
            font-weight: 600;
        }

        .shot-meta {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 0.75rem;
            margin-top: 0.65rem;
            color: #777;
            font-size: 0.875rem;
        }

        .shot-designer {
            overflow: hidden;
            color: #555;
            text-overflow: ellipsis;
            white-space: nowrap;
        }

        .shot-likes {
            flex-shrink: 0;
            color: #ea4c89;
            font-weight: 600;
        }

        .site-footer {
            padding: 1.5rem 0;
            border-top: 1px solid #f1f1f1;
            color: #666;
            font-size: 0.9rem;
        }
    </style>
</head>
<body>
    <nav class="navbar navbar-expand-lg site-navbar">
        <div class="container-fluid px-4 px-lg-5">
            <button class="navbar-toggler border-0" type="button" data-bs-toggle="collapse"
                    data-bs-target="#mainNavigation" aria-controls="mainNavigation"
                    aria-expanded="false" aria-label="Toggle navigation">
                <span class="navbar-toggler-icon"></span>
            </button>

            <div class="collapse navbar-collapse" id="mainNavigation">
                <ul class="navbar-nav align-items-lg-center">
                    <li class="nav-item">
                        <a class="nav-link" href="#inspiration">Inspiration</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#find-work">Find Work</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#learn-design">Learn Design</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#go-pro">Go Pro</a>
                    </li>
                </ul>

                <ul class="navbar-nav ms-auto align-items-lg-center">
                    <li class="nav-item">
                        <a class="nav-link sign-in-link" href="#sign-in">Sign In</a>
                    </li>
                    <li class="nav-item ms-lg-1">
                        <a class="nav-link sign-up-button" href="#sign-up">Sign Up</a>
                    </li>
                </ul>
            </div>
        </div>
    </nav>

    <main>
        <section class="hero">
            <h1>Find your next design inspiration.</h1>
            <p>Discover fresh ideas, explore great work, and make something wonderful.</p>
            <form class="search-form d-flex" action="/" method="get" role="search">
                <label class="visually-hidden" for="site-search">Search design inspiration</label>
                <input class="form-control" id="site-search" type="search" name="q"
                       placeholder="Search creative work..." aria-label="Search creative work">
                <button class="btn search-button" type="submit">Search</button>
            </form>
            <a class="btn explore-button" href="#shots">Explore</a>
        </section>

        <section class="shots-section container" id="shots" aria-labelledby="shots-heading">
            <h2 class="h3 mb-4" id="shots-heading">Explore inspiring shots</h2>
            <div class="row g-4">
                <article class="col-12 col-sm-6 col-lg-4 shot-card">
                    <div class="shot-thumbnail shot-thumbnail--coral" role="img" aria-label="Abstract coral gradient design">
                        <span>Aa</span>
                    </div>
                    <h3>Bold type, bright ideas</h3>
                    <div class="shot-meta">
                        <span class="shot-designer">Maya Chen</span>
                        <span class="shot-likes" aria-label="1,240 likes">♥ 1.2k</span>
                    </div>
                </article>
                <article class="col-12 col-sm-6 col-lg-4 shot-card">
                    <div class="shot-thumbnail shot-thumbnail--blue" role="img" aria-label="Abstract blue gradient design">
                        <span>01</span>
                    </div>
                    <h3>Calm by design</h3>
                    <div class="shot-meta">
                        <span class="shot-designer">Alex Rivera</span>
                        <span class="shot-likes" aria-label="986 likes">♥ 986</span>
                    </div>
                </article>
                <article class="col-12 col-sm-6 col-lg-4 shot-card">
                    <div class="shot-thumbnail shot-thumbnail--purple" role="img" aria-label="Abstract purple gradient design">
                        <span>POP</span>
                    </div>
                    <h3>Playful brand worlds</h3>
                    <div class="shot-meta">
                        <span class="shot-designer">Jordan Lee</span>
                        <span class="shot-likes" aria-label="2,310 likes">♥ 2.3k</span>
                    </div>
                </article>
                <article class="col-12 col-sm-6 col-lg-4 shot-card">
                    <div class="shot-thumbnail shot-thumbnail--green" role="img" aria-label="Abstract green gradient design">
                        <span>Go</span>
                    </div>
                    <h3>Fresh from the studio</h3>
                    <div class="shot-meta">
                        <span class="shot-designer">Sam Okafor</span>
                        <span class="shot-likes" aria-label="754 likes">♥ 754</span>
                    </div>
                </article>
                <article class="col-12 col-sm-6 col-lg-4 shot-card">
                    <div class="shot-thumbnail shot-thumbnail--gold" role="img" aria-label="Abstract golden gradient design">
                        <span>Sun</span>
                    </div>
                    <h3>Warm, welcoming spaces</h3>
                    <div class="shot-meta">
                        <span class="shot-designer">Priya Nair</span>
                        <span class="shot-likes" aria-label="1,680 likes">♥ 1.7k</span>
                    </div>
                </article>
                <article class="col-12 col-sm-6 col-lg-4 shot-card">
                    <div class="shot-thumbnail shot-thumbnail--dark" role="img" aria-label="Abstract dark gradient design">
                        <span>FX</span>
                    </div>
                    <h3>Shape the unexpected</h3>
                    <div class="shot-meta">
                        <span class="shot-designer">Noah Williams</span>
                        <span class="shot-likes" aria-label="542 likes">♥ 542</span>
                    </div>
                </article>
            </div>
        </section>
    </main>

    <footer class="site-footer">
        <div class="container d-flex flex-column flex-sm-row justify-content-between align-items-center gap-2">
            <span class="fw-semibold">Pavithran G</span>
            <span>Register No: 26010348</span>
        </div>
    </footer>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
~~~


## OUTPUT:
<img width="1915" height="931" alt="Screenshot 2026-12-09 203858" src="https://github.com/user-attachments/assets/118b4a10-76fe-49b4-88aa-d0aa1ce574c0" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
