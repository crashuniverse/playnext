# PlayNext

**PlayNext** is a TV-first web application designed to fix the "choice paralysis" problem on Netflix India. By combining the Netflix catalog availability with rich metadata (IMDb ratings, votes, genres) from OMDb/TMDB, it allows users to find high-quality content efficiently without the noise.

## Project Structure

- **src/server.js**: Main Application entry point.
- **src/database/**: Stores the SQLite database (`movies.db`).
- **src/intelligence/**: Contains the raw data (`netflix_titles.csv`) and ingestion scripts (`ingest.js`).
- **src/views/**: EJS templates for the frontend.
- **src/public/**: Static assets (CSS, images).

## Setup

1.  **Install Dependencies:**
    ```bash
    npm install
    ```

2.  **Environment Variables:**
    Create a `.env` file in the root directory:
    ```env
    PORT=3000
    OMDB_API_KEY=your_api_key_here
    ```

3.  **Data Ingestion:**
    Place your `netflix_titles.csv` in `src/intelligence/` and run:
    ```bash
    npm run ingest
    ```

4.  **Run Dev Server:**
    ```bash
    npm run dev
    ```

## Roadmap

- [ ] **Phase 1**: Project Initialization (Current)
- [ ] **Phase 2**: Data Ingestion Pipeline (CSV + External API)
- [ ] **Phase 3**: Backend Filtering Logic
- [ ] **Phase 4**: TV-friendly UI Implementation
