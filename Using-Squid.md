### Implement ISquidRenderer

`   /// <summary>
    /// And empty implementation of the ISquidRenderer interface.
    /// This is the default value of Gui.Renderer.
    /// </summary>
    public sealed class NoRenderer : ISquidRenderer
    {
        public void StartBatch() { }
        public void EndBatch(bool final) { }
        public int GetFont(string name) { return -1; }
        public int GetTexture(string name) { return -1; }
        public Point GetTextSize(string text, int font) { return new Point(); }
        public Point GetTextureSize(int texture) { return new Point(); }
        public void Scissor(int x, int y, int width, int height) { }
        public void DrawBox(int x, int y, int width, int height, int color) { }
        public void DrawTexture(int texture, int x, int y, int width, int height, Rectangle source, int color) { }
        public void DrawText(string text, int x, int y, int font, int color) { }
        public void Dispose() { }
    }`