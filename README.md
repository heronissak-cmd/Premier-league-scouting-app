// src/app/page.tsx
import Image from "next/image";
import { Search, Filter } from "lucide-react";
import { useState } from "react";

// Mock data – 30 top young Premier League talents (Dec 2025)
const youngTalents = [
  { id: 1, name: "Lamine Yamal", age: 18, position: "RW", club: "Arsenal", nation: "Spain", value: "€180m", potential: 94, photo: "/players/yamal.jpg" },
  { id: 2, name: "Archie Gray", age: 19, position: "CM/DM", club: "Tottenham", nation: "England", value: "€70m", potential: 90, photo: "/players/gray.jpg" },
  { id: 3, name: "Ethan Nwaneri", age: 17, position: "AM/RW", club: "Arsenal", nation: "England", value: "€60m", potential: 92, photo: "/players/nwaneri.jpg" },
  { id: 4, name: "Kobbie Mainoo", age: 19, position: "CM", club: "Manchester United", nation: "England", value: "€90m", potential: 91, photo: "/players/mainoo.jpg" },
  { id: 5, name: "Rico Lewis", age: 20, position: "RB/CM", club: "Manchester City", nation: "England", value: "€65m", potential: 89, photo: "/players/lewis.jpg" },
  { id: 6, name: "Leny Yoro", age: 19, position: "CB", club: "Manchester United", nation: "France", value: "€100m", potential: 91, photo: "/players/yoro.jpg" },
  { id: 7, name: "Savinho", age: 20, position: "LW/RW", club: "Manchester City", nation: "Brazil", value: "€80m", potential: 90, photo: "/players/savinho.jpg" },
  { id: 8, name: "Lewis Miley", age: 18, position: "CM", club: "Newcastle", nation: "England", value: "€55m", potential: 89, photo: "/players/miley.jpg" },
  { id: 9, name: "Jadon Sancho", age: 24, position: "LW/RW", club: "Chelsea (loan)", nation: "England", value: "€50m", potential: 87, photo: "/players/sancho.jpg" },
  { id: 10, name: "Evan Ferguson", age: 19, position: "ST", club: "Brighton", nation: "Ireland", value: "€90m", potential: 90, photo: "/players/ferguson.jpg" },
  // Add more... (30+ players recommended)
];

export default function ScoutingDashboard() {
  const [search, setSearch] = useState("");
  const [positionFilter, setPositionFilter] = useState("All");
  const [clubFilter, setClubFilter] = useState("All");
  const [sortBy, setSortBy] = useState("potential");

  const positions = ["All", "GK", "RB", "CB", "LB", "DM", "CM", "AM", "RW", "LW", "ST"];
  const clubs = ["All", "Arsenal", "Manchester City", "Manchester United", "Liverpool", "Chelsea", "Tottenham", "Newcastle", "Brighton", "Aston Villa", "West Ham"];

  const filteredPlayers = youngTalents
    .filter(p => 
      p.name.toLowerCase().includes(search.toLowerCase()) &&
      (positionFilter === "All" || p.position.includes(positionFilter)) &&
      (clubFilter === "All" || p.club === clubFilter)
    )
    .sort((a, b) => {
      if (sortBy === "potential") return b.potential - a.potential;
      if (sortBy === "value") return parseInt(b.value) - parseInt(a.value);
      if (sortBy === "age") return a.age - b.age;
      return 0;
    });

  return (
    <>
      <div className="min-h-screen bg-gray-50">
        {/* Header */}
        <header className="bg-gradient-to-r from-blue-700 to-purple-700 text-white shadow-lg">
          <div className="max-w-7xl mx-auto px-4 py-8">
            <h1 className="text-4xl md:text-5xl font-bold text-center">
              Premier League Young Stars Scouting 2025/26
            </h1>
            <p className="text-center mt-3 text-lg opacity-90">Tracking the best U23 talents in the Premier League</p>
          </div>
        </header>

        {/* Filters */}
        <div className="max-w-7xl mx-auto px-4 py-6">
          <div className="bg-white rounded-xl shadow-md p-6 mb-8">
            <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
              <div className="relative">
                <Search className="absolute left-3 top-3 h-5 w-5 text-gray-400" />
                <input
                  type="text"
                  placeholder="Search player..."
                  className="w-full pl-10 pr-4 py-3 border rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
                  value={search}
                  onChange={(e) => setSearch(e.target.value)}
                />
              </div>

              <select
                className="px-4 py-3 border rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
                value={positionFilter}
                onChange={(e) => setPositionFilter(e.target.value)}
              >
                {positions.map(pos => (
                  <option key={pos} value={pos}>{pos === "All" ? "All Positions" : pos}</option>
                ))}
              </select>

              <select
                className="px-4 py-3 border rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
                value={clubFilter}
                onChange={(e) => setClubFilter(e.target.value)}
              >
                {clubs.map(club => (
                  <option key={club} value={club}>{club === "All" ? "All Clubs" : club}</option>
                ))}
              </select>

              <select
                className="px-4 py-3 border rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
                value={sortBy}
                onChange={(e) => setSortBy(e.target.value)}
              >
                <option value="potential">Sort by Potential</option>
                <option value="value">Sort by Market Value</option>
                <option value="age">Sort by Age (youngest)</option>
              </select>
            </div>
          </div>

          {/* Player Grid */}
          <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
            {filteredPlayers.map(player => (
              <div key={player.id} className="bg-white rounded-xl shadow-lg overflow-hidden hover:shadow-2xl transition transform hover:-translate-y-2">
                <div className="h-64 bg-gray-200 border-2 border-dashed border-gray-300 relative">
                  {/* Replace with real photos or use placeholder */}
                  <div className="absolute inset-0 flex items-center justify-center bg-gradient-to-t from-black/60 to-transparent">
                    <span className="text-white text-2xl font-bold">{player.name.split(" ")[0][0]}{player.name.split(" ")[1][0]}</span>
                  </div>
                </div>

                <div className="p-5">
                  <h3 className="text-xl font-bold text-gray-800">{player.name}</h3>
                  <div className="flex justify-between text-sm text-gray-600 mt-2">
                    <span>{player.age} years</span>
                    <span className="font-medium">{player.position}</span>
                  </div>
                  <div className="flex items-center gap-2 mt-3">
                    <span className="text-lg font-semibold text-blue-600">{player.club}</span>
                  </div>
                  <div className="mt-4 flex justify-between items-center">
                    <div>
                      <p className="text-sm text-gray-500">Market Value</p>
                      <p className="text-2xl font-bold text-green-600">{player.value}</p>
                    </div>
                    <div className="text-right">
                      <p className="text-sm text-gray-500">Potential</p>
                      <p className="text-2xl font-bold text-purple-600">{player.potential}</p>
                    </div>
                  </div>
                  <div className="mt-4 flex gap-2">
                    <span className="px-3 py# Premier-league-scouting-app
For scouting young players around the world 
