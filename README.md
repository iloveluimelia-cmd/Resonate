<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RESONANT - Phonology & Resonance</title>
    <script src="https://unpkg.com/react@18/umd/react.development.js"></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap');
        body { font-family: 'Inter', sans-serif; }
        .gauge-transition { transition: stroke-dashoffset 0.8s ease-out; }
    </style>
</head>
<body class="bg-slate-50 text-slate-900">
    <div id="root"></div>

    <script type="text/babel">
        const { useState, useCallback, useMemo } = React;

        // =========================================================
        // 1. PHONOLOGY LOGIC (Silent E & Y Rules Included)
        // =========================================================
        const VOWELS = new Set(["a", "e", "i", "o", "u"]);
        const CONSONANTS = new Set(["b", "c", "d", "f", "g", "h", "j", "k", "l", "m", "n", "p", "q", "r", "s", "t", "v", "w", "x", "y", "z"]);
        const RESONANT_CONSONANTS = new Set(["r", "l", "m", "n"]);
        const DIGRAPHS_CONSONANT = ["ch", "sh", "th", "ph", "wh", "ng", "ck", "qu", "gh"];

        const stripPunctuation = (w) => w.replace(/[^a-zA-Z'-]/g, "");
        const isVowelChar = (ch) => VOWELS.has(ch.toLowerCase());
        const isConsonantChar = (ch) => CONSONANTS.has(ch.toLowerCase());

        const isInitialYVowel = (word) => {
            const w = word.toLowerCase();
            return w.length >= 2 && w[0] === 'y' && isConsonantChar(w[1]);
        };

        const hasSilentE = (word) => {
            const w = word.toLowerCase();
            if (w.length < 2 || w.slice(-1) !== 'e' || !isConsonantChar(w.slice(-2, -1))) return false;
            if (new Set(['be', 'me', 'he', 'she', 'we', 'the', 'ye']).has(w)) return false;
            if (w.length >= 3 && w.slice(-2) === 'le' && isConsonantChar(w.slice(-3, -2))) return false;
            return true;
        };

        const getInitialSound = (w) => {
            if (w.length >= 2 && DIGRAPHS_CONSONANT.includes(w.toLowerCase().slice(0, 2))) return w.slice(0, 2);
            return w[0] || "";
        };

        const getFinalSound = (w) => {
            if (hasSilentE(w)) {
                if (w.length >= 3 && DIGRAPHS_CONSONANT.includes(w.toLowerCase().slice(-3, -1))) return w.slice(-3, -1);
                return w.slice(-2, -1);
            }
            if (w.length >= 2 && DIGRAPHS_CONSONANT.includes(w.toLowerCase().slice(-2))) return w.slice(-2);
            return w.slice(-1);
        };

        const classifyWord = (word) => {
            const clean = stripPunctuation(word);
            const w = clean.toLowerCase();
            const initSound = getInitialSound(w);
            const finSound = getFinalSound(w);
            const initVowel = isInitialYVowel(w) || (!DIGRAPHS_CONSONANT.includes(initSound) && isVowelChar(initSound));
            const finCons = DIGRAPHS_CONSONANT.includes(finSound) || isConsonantChar(finSound);
            
            let type = finCons ? (initVowel ? "VC" : "CVC") : (initVowel ? "V" : "CV");
            let resonant;
            const endIndex = hasSilentE(w) ? w.length - 2 : w.length - 1;
            for (let i = endIndex; i >= 0; i--) {
                if (RESONANT_CONSONANTS.has(w[i])) { type = "RC"; resonant = w[i]; break; }
                if (isVowelChar(w[i])) break;
            }

            return { word, clean, syllableType: type, finalSound: finSound, initialSound: initSound, finalIsConsonant: finCons, initialIsVowel: initVowel, finalResonant: resonant };
        };

        const analyzeWords = (sentence) => sentence.split(/\s+/).filter(w => w.length > 0).map(classifyWord);

        const detectClashes = (analyses) => {
            const clashes = [];
            for (let i = 0; i < analyses.length - 1; i++) {
                const cur = analyses[i];
                const nxt = analyses[i+1];
                if (!cur.finalIsConsonant || nxt.initialIsVowel) continue;
                
                const nxtInit = nxt.initialSound.toLowerCase();
                if (cur.finalResonant && RESONANT_CONSONANTS.has(nxtInit)) {
                    clashes.push({ 
                        wordIndex: i, 
                        type: "RC", 
                        severity: cur.finalResonant === nxtInit ? "energetic" : "mild",
                        description: `"${cur.clean}" (${cur.finalResonant}) + "${nxt.clean}" (${nxtInit})` 
                    });
                } else {
                    clashes.push({ wordIndex: i, type: "C→C", severity: "mild", description: `"${cur.clean}" ends in '${cur.finalSound}' + "${nxt.clean}" starts with '${nxtInit}'` });
                }
            }
            return clashes;
        };

        // =========================================================
        // 2. CHAMBERS DATA (Keyword Resonance)
        // =========================================================
        const CHAMBERS = [
            { id: 1, name: "Root", element: "Earth", color: "#b91c1c", textColor: "text-red-800", bgLight: "bg-red-50", border: "border-red-200", keywords: ["anchor", "base", "core", "ground", "home", "iron", "rock", "root", "solid", "stone", "blood", "body", "bone", "breath", "skin", "skull", "spine", "weight", "cave", "clay", "dark", "deep", "dirt", "earth", "hard", "heavy", "mud", "soil", "build", "fight", "firm", "press", "push", "safe", "tough"], targetFlow: 70 },
            { id: 2, name: "Sacral", element: "Water", color: "#c2410c", textColor: "text-orange-800", bgLight: "bg-orange-50", border: "border-orange-200", keywords: ["bath", "drift", "drink", "flood", "flow", "fluid", "lake", "liquid", "melt", "mist", "ocean", "pool", "rain", "river", "sea", "tide", "water", "wave", "wet", "ache", "crave", "dance", "desire", "dream", "feel", "joy", "kiss", "love", "soft", "sweet", "touch", "warm", "birth", "bloom", "give", "make", "open", "silk"], targetFlow: 78 },
            { id: 4, name: "Heart", element: "Air", color: "#15803d", textColor: "text-green-800", bgLight: "bg-green-50", border: "border-green-200", keywords: ["adore", "care", "cherish", "dear", "embrace", "gentle", "grace", "heal", "heart", "hold", "kind", "love", "peace", "pure", "safe", "soft", "soul", "sweet", "tender", "trust", "warm", "airy", "breath", "breeze", "float", "light", "rise", "sky", "soar", "wind", "wing", "bloom", "free", "hope", "space", "still"], targetFlow: 88 },
            { id: 7, name: "Crown", element: "Pure Consciousness", color: "#7e22ce", textColor: "text-purple-800", bgLight: "bg-purple-50", border: "border-purple-200", keywords: ["being", "bliss", "crown", "ever", "holy", "now", "one", "peace", "pure", "real", "soul", "union", "unity", "whole", "cosmic", "divine", "eternal", "ether", "infinite", "light", "spirit", "vast", "awake", "calm", "clear", "quiet", "still"], targetFlow: 92 }
        ];

        const scoreResonance = (analyses, chamber) => {
            if (!chamber) return 0;
            const words = analyses.map(a => a.clean.toLowerCase());
            const contentWords = words.filter(w => w.length > 2);
            if (contentWords.length === 0) return 0;
            const matches = contentWords.filter(w => chamber.keywords.some(k => w.includes(k) || k.includes(w)));
            return Math.round((matches.length / contentWords.length) * 100);
        };

        // =========================================================
        // 3. UI COMPONENTS
        // =========================================================
        function Gauge({ value, label, color, target }) {
            const circ = 2 * Math.PI * 28;
            const offset = circ - (value / 100) * circ;
            return (
                <div className="bg-white rounded-3xl p-6 border border-slate-200 shadow-sm flex flex-col items-center">
                    <div className="relative w-24 h-24 mb-3">
                        <svg className="w-24 h-24 -rotate-90" viewBox="0 0 64 64">
                            <circle cx="32" cy="32" r="28" fill="none" stroke="#f1f5f9" strokeWidth="6" />
                            <circle cx="32" cy="32" r="28" fill="none" stroke={color} strokeWidth="6" 
                                    strokeDasharray={circ} strokeDashoffset={offset} strokeLinecap="round" className="gauge-transition" />
                        </svg>
                        <div className="absolute inset-0 flex flex-col items-center justify-center">
                            <span className="text-xl font-black text-slate-800">{value}%</span>
                            {target && <span className="text-[8px] font-bold text-slate-400">TARGET {target}%</span>}
                        </div>
                    </div>
                    <span className="text-[10px] font-black uppercase tracking-widest text-slate-400">{label}</span>
                </div>
            );
        }

        function App() {
            const [input, setInput] = useState("The breath of every river echoes on our open air");
            const [sentence, setSentence] = useState(input);
            const [selectedId, setSelectedId] = useState(null);

            const analyses = useMemo(() => analyzeWords(sentence), [sentence]);
            const clashes = useMemo(() => detectClashes(analyses), [analyses]);
            const chamber = CHAMBERS.find(c => c.id === selectedId) || null;
            
            const flowScore = analyses.length < 2 ? 100 : Math.round(((analyses.length - 1 - clashes.length) / (analyses.length - 1)) * 100);
            const resonanceScore = scoreResonance(analyses, chamber);

            return (
                <div className="max-w-2xl mx-auto px-4 py-10 space-y-8">
                    <header className="flex justify-between items-end">
                        <div>
                            <h1 className="text-4xl font-black tracking-tighter text-slate-900 italic">RESONANT</h1>
                            <p className="text-slate-500 text-xs font-medium">Vibrational Writing Tool</p>
                        </div>
                        {chamber && (
                            <div className={`px-4 py-1 rounded-full border text-[10px] font-bold ${chamber.badge || 'bg-slate-100 text-slate-600'}`}>
                                ACTIVE: {chamber.name.toUpperCase()}
                            </div>
                        )}
                    </header>

                    {/* Input */}
                    <div className="bg-white rounded-[2rem] border-2 border-slate-200 p-6 shadow-xl shadow-slate-200/50">
                        <textarea value={input} onChange={(e) => setInput(e.target.value)}
                                  className="w-full bg-transparent border-none p-0 text-xl font-medium focus:ring-0 min-h-[140px] placeholder-slate-300"
                                  placeholder="Enter your text..." />
                        <button onClick={() => setSentence(input)} 
                                className="mt-4 bg-slate-900 text-white px-10 py-3 rounded-full font-bold hover:scale-105 transition-transform active:scale-95">
                            CALIBRATE
                        </button>
                    </div>

                    {/* Gauges */}
                    <div className="grid grid-cols-2 gap-4">
                        <Gauge value={flowScore} label="Flow (Phonology)" color="#6366f1" target={chamber?.targetFlow} />
                        <Gauge value={resonanceScore} label="Chamber Resonance" color={chamber ? chamber.color : "#94a3b8"} />
                    </div>

                    {/* Chamber Selector */}
                    <div className="flex gap-2 justify-between">
                        {CHAMBERS.map(c => (
                            <button key={c.id} onClick={() => setSelectedId(c.id === selectedId ? null : c.id)}
                                    className={`flex-1 py-4 rounded-2xl border-2 transition-all ${selectedId === c.id ? `${c.border} ${c.bgLight}` : 'border-slate-100 bg-white'}`}>
                                <div className="w-3 h-3 rounded-full mx-auto mb-2" style={{backgroundColor: c.color}} />
                                <div className={`text-[10px] font-black ${selectedId === c.id ? c.textColor : 'text-slate-400'}`}>{c.name.toUpperCase()}</div>
                            </button>
                        ))}
                    </div>

                    {/* Syllable Visualization */}
                    <div className="flex flex-wrap gap-2">
                        {analyses.map((w, i) => (
                            <div key={i} className="flex items-center gap-1">
                                <div className="bg-white border border-slate-200 px-3 py-2 rounded-xl">
                                    <div className="text-[7px] font-black text-slate-400 mb-1">{w.syllableType}</div>
                                    <div className="text-sm font-bold text-slate-700">{w.word}</div>
                                </div>
                            </div>
                        ))}
                    </div>

                    {/* Clash Warnings */}
                    {clashes.length > 0 && (
                        <div className="bg-rose-50 border border-rose-100 rounded-3xl p-6">
                            <h4 className="text-[10px] font-black text-rose-500 uppercase tracking-widest mb-4">Friction Points Detected</h4>
                            <div className="space-y-2">
                                {clashes.map((c, i) => (
                                    <div key={i} className="flex items-center gap-3 text-sm text-rose-900 font-bold">
                                        <span className="opacity-40">⚡</span>
                                        {c.description}
                                    </div>
                                ))}
                            </div>
                        </div>
                    )}
                </div>
            );
        }

        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(<App />);
    </script>
</body>
</html>
