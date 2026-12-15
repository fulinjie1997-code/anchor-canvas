# AnchorCanvas

Keep AI-video characters consistent across shots: lock face / wardrobe / voice / scene
anchors (hashed, so they can't drift silently), compile every shot prompt from the same
anchors, generate each character's dialogue as one continuous take per scene, and gate
the cut with machine QC (black frames, freeze, silence ratio, loudness, transcript match)
before human review.

Open `index.html` — one self-contained file, no build step, demo data is fictional.
Edit dialogue/action/camera/seconds, recompile prompts, watch the QC gate react,
export the scene JSON for your own pipeline.
