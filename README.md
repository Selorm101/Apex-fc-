"use client";

import { useState, useEffect } from "react";
import { Trophy, Zap, Users, Calendar, Wallet, ChevronRight, ShieldCheck } from "lucide-react";

export default function HomePage() {
  const [tournaments, setTournaments] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetchTournaments();
  }, []);

  const fetchTournaments = async () => {
    try {
      const response = await fetch("/api/tournaments/list?limit=6&status=active");
      if (!response.ok) throw new Error("Failed to fetch tournaments");
      const data = await response.json();
      setTournaments(data.data);
    } catch (error) {
      console.error("Error:", error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="min-h-screen bg-[#050505] text-white selection:bg-cyan-500 selection:text-black font-sans">
      {/* Navigation */}
      <nav className="border-b border-white/10 px-6 py-4 bg-black/60 backdrop-blur-xl sticky top-0 z-50">
        <div className="max-w-7xl mx-auto flex items-center justify-between">
          <div className="flex items-center gap-2 group cursor-pointer">
            <div className="w-9 h-9 bg-cyan-500 rounded-lg flex items-center justify-center shadow-[0_0_15px_rgba(6,182,212,0.5)] group-hover:rotate-12 transition-transform">
              <Trophy size={20} className="text-black" />
            </div>
            <h1 className="text-2xl font-black tracking-tighter italic uppercase text-white">Apex <span className="text-cyan-500 text-sm">FC</span></h1>
          </div>
          <div className="hidden md:flex items-center gap-8">
            <a href="/leaderboard" className="text-xs font-bold uppercase tracking-widest text-gray-400 hover:text-cyan-400 transition-colors">Rankings</a>
            <a href="/tournaments" className="text-xs font-bold uppercase tracking-widest text-gray-400 hover:text-cyan-400 transition-colors">Arena</a>
            <a href="/profile" className="text-xs font-bold uppercase tracking-widest text-gray-400 hover:text-cyan-400 transition-colors">Identity</a>
            <a href="/wallet" className="flex items-center gap-2 bg-white/5 border border-white/10 px-4 py-2 rounded-full hover:bg-white/10 transition-all">
              <Wallet size={14} className="text-cyan-400" />
              <span className="text-xs font-bold">₵0.00</span>
            </a>
          </div>
        </div>
      </nav>

      {/* Hero Section */}
      <section className="relative px-6 py-24 lg:py-32 overflow-hidden border-b border-white/5">
        {/* Animated Background Glows */}
        <div className="absolute top-[-10%] right-[-10%] w-[500px] h-[500px] bg-cyan-500/10 blur-[120px] rounded-full animate-pulse"></div>
        <div className="absolute bottom-[-10%] left-[-10%] w-[400px] h-[400px] bg-blue-600/10 blur-[100px] rounded-full"></div>

        <div className="max-w-7xl mx-auto relative z-10">
          <div className="max-w-3xl">
            <div className="inline-flex items-center gap-2 bg-cyan-500/10 border border-cyan-500/20 rounded-full px-4 py-1.5 mb-8">
              <Zap size={14} className="text-cyan-400 animate-bounce" />
              <span className="text-[10px] font-black uppercase tracking-[0.2em] text-cyan-400">
                Project Egoist Active
              </span>
            </div>
            <h2 className="text-6xl lg:text-8xl font-black mb-6 tracking-tighter leading-none uppercase italic">
              Level Up Your <br />
              <span className="text-transparent bg-clip-text bg-gradient-to-r from-cyan-400 to-blue-600">Game Engine</span>
            </h2>
            <p className="text-xl text-gray-400 mb-10 max-w-xl leading-relaxed">
              Ghana's elite EA FC Mobile community. Prove your skill in the 1-100 ladder, win GHS prizes, and dominate the ranking.
            </p>
            <div className="flex flex-wrap items-center gap-4">
              <a href="/tournaments" className="bg-cyan-500 text-black px-8 py-4 rounded-sm font-black uppercase tracking-wider hover:bg-cyan-400 transition-all shadow-[0_0_20px_rgba(6,182,212,0.3)]">
                Enter Arena
              </a>
              <a href="/leaderboard" className="group flex items-center gap-3 border border-white/10 bg-white/5 text-white px-8 py-4 rounded-sm font-black uppercase tracking-wider hover:bg-white/10 transition-all">
                View Rankings <ChevronRight size={18} className="group-hover:translate-x-1 transition-transform" />
              </a>
            </div>
          </div>
        </div>
      </section>

      {/* Pillars Section */}
      <section className="px-6 py-24 bg-[#080808]">
        <div className="max-w-7xl mx-auto">
          <div className="flex flex-col md:flex-row md:items-end justify-between mb-16 gap-4">
            <div>
              <p className="text-cyan-500 font-mono text-xs uppercase tracking-[0.3em] mb-2">The Architecture</p>
              <h3 className="text-4xl font-black uppercase italic tracking-tighter">Four Pillars of Apex</h3>
            </div>
            <p className="text-gray-500 max-w-md text-sm">Our automated system handles the logic so you can focus on the pitch. No delays, no stress.</p>
          </div>
          
          <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
            {[
              { title: "AI Scoring", icon: ShieldCheck, desc: "Neural net verification of match screenshots. Fraud-proof logic." },
              { title: "Apex Wallet", icon: Wallet, desc: "Integrated Paystack payments. 75% Prize Pools. Instant MoMo cashouts." },
              { title: "Egoist Identity", icon: Users, desc: "Public 1-100 Ranking. Tier-based cosmetic borders and badges." },
              { title: "Smart Logistics", icon: Calendar, desc: "AI-driven match windows. Automated walkovers for no-shows." }
            ].map((pillar, i) => (
              <div key={i} className="group bg-[#0D0D0D] border border-white/5 p-8 rounded-2xl hover:border-cyan-500/50 hover:bg-[#111111] transition-all duration-500">
                <pillar.icon size={32} className="text-cyan-500 mb-6 group-hover:scale-110 transition-transform" />
                <h4 className="text-lg font-black uppercase italic mb-3 tracking-tight">{pillar.title}</h4>
                <p className="text-sm text-gray-500 leading-relaxed">{pillar.desc}</p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Active Tournaments */}
      <section className="px-6 py-24 relative">
        <div className="max-w-7xl mx-auto">
          <div className="flex items-center justify-between mb-12">
            <h3 className="text-3xl font-black uppercase italic tracking-tighter">
              Active <span className="text-cyan-500">Arenas</span>
            </h3>
            <a href="/tournaments" className="text-xs font-bold uppercase tracking-widest text-cyan-500 hover:text-white transition-colors">
              Full List →
            </a>
          </div>

          {loading ? (
            <div className="flex flex-col items-center justify-center py-24 border border-dashed border-white/10 rounded-3xl">
              <div className="w-12 h-12 border-4 border-cyan-500 border-t-transparent rounded-full animate-spin mb-4"></div>
              <p className="text-gray-500 font-mono text-xs uppercase animate-pulse">Syncing with Server...</p>
            </div>
          ) : tournaments.length === 0 ? (
            <div className="text-center py-24 bg-[#0D0D0D] rounded-3xl border border-white/5">
              <p className="text-gray-500 font-mono uppercase text-xs tracking-widest">No Active Battles in your region</p>
            </div>
          ) : (
            <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
              {tournaments.map((tournament) => (
                <div key={tournament.id} className="group bg-[#0D0D0D] border border-white/10 rounded-2xl overflow-hidden hover:border-cyan-500/40 transition-all">
                  <div className="p-8">
                    <div className="flex justify-between items-start mb-6">
                      <h4 className="text-xl font-black uppercase italic leading-tight group-hover:text-cyan-400 transition-colors">
                        {tournament.tournament_name}
                      </h4>
                      <span className="bg-white/5 border border-white/10 px-3 py-1 rounded text-[10px] font-bold uppercase tracking-tighter">
                        {tournament.format.replace('_', ' ')}
                      </span>
                    </div>
                    
                    <div className="space-y-4 mb-8">
                       <div className="flex justify-between border-b border-white/5 pb-2">
                         <span className="text-[10px] uppercase font-bold text-gray-500 tracking-widest">Buy In</span>
                         <span className="text-sm font-black text-cyan-400">₵{(tournament.entry_fee / 100).toFixed(2)}</span>
                       </div>
                       <div className="flex justify-between border-b border-white/5 pb-2">
                         <span className="text-[10px] uppercase font-bold text-gray-500 tracking-widest">Prize Pool</span>
                         <span className="text-sm font-black text-white">{tournament.prize_pool_percentage}%</span>
                       </div>
                    </div>

                    <a href={`/tournaments/${tournament.id}`} className="w-full bg-white text-black py-3 rounded font-black uppercase text-xs tracking-widest hover:bg-cyan-500 transition-colors text-center block">
                      Join Tournament
                    </a>
                  </div>
                </div>
              ))}
            </div>
          )}
        </div>
      </section>

      {/* Footer / CTA */}
      <footer className="px-6 py-24 bg-black border-t border-white/10 text-center">
        <div className="max-w-2xl mx-auto">
          <h3 className="text-4xl font-black uppercase italic tracking-tighter mb-6">Unleash Your <span className="text-cyan-500">Ego</span></h3>
          <p className="text-gray-500 mb-10 text-sm leading-relaxed">
            The Apex FC Project is more than a league. It's a hierarchy. Rank up to unlock exclusive streetwear designs and higher stakes.
          </p>
          <div className="flex justify-center gap-6">
             <a href="#" className="text-gray-600 hover:text-white transition-colors"><Zap size={20}/></a>
             <a href="#" className="text-gray-600 hover:text-white transition-colors"><Trophy size={20}/></a>
             <a href="#" className="text-gray-600 hover:text-white transition-colors"><Users size={20}/></a>
          </div>
          <p className="mt-12 text-[10px] font-mono text-gray-700 uppercase tracking-widest">© 2026 APEX FC // ACCRA BRANCH</p>
        </div>
      </footer>
    </div>
  );
}
