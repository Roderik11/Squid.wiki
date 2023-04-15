### Implement ISquidRenderer

    public sealed class NoRenderer : ISquidRenderer // This is the default value of Gui.Renderer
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
    }

### Initialize Squid with your renderer implementation I

            Gui.Renderer = new MyCustomRenderer();

### Create a desktop and controls

            var desktop = new Desktop();
            desktop.Controls.Add(new Button());

### Update and Draw

            // gameloop update
            desktop.Update();
            // gameloop draw
            desktop.Draw();
