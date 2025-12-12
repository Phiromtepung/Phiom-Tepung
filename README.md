const movies = [
    { title: "Avatar", poster: "https://i.imgur.com/n8Z8Q1i.jpeg" },
    { title: "Avengers: Endgame", poster: "https://i.imgur.com/8eOZB1p.jpeg" },
    { title: "Joker", poster: "https://i.imgur.com/EWwS3Lw.jpeg" },
    { title: "Interstellar", poster: "https://i.imgur.com/7u5j9fR.jpeg" },
];

function displayMovies(list) {
    const container = document.getElementById("movie-list");
    container.innerHTML = "";
    list.forEach(m => {
        container.innerHTML += `
        <div class="movie">
            <img src="${m.poster}" alt="${m.title}">
            <h3>${m.title}</h3>
        </div>
        `;
    });
}

document.getElementById("search").addEventListener("input", function() {
    const keyword = this.value.toLowerCase();
    const filtered = movies.filter(m => m.title.toLowerCase().includes(keyword));
    displayMovies(filtered);
});

displayMovies(movies);
