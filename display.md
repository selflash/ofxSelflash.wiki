### display/Stage ###
    static Stage* instance()  
    static void clear() 

    void setup()  
    void update()
    void draw()  

    int stageWidth()  
    int stageHeight()  

    int mouseX()  
    int mouseY()  

    InteractiveObject* focus() 
    DisplayObject* topMostHitDisplayObject();
    DisplayObject* topMostHitDisplayObjectPrev();
    InteractiveObject* topMostHitInteractiveObject();
    InteractiveObject* topMostHitInteractiveObjectPrev();
    DisplayObject* getMostHitDisplayObject(int x, int y);

    void priority(ofEventOrder value);
 
### display/MovieClip ###
            MovieClip(int maxFrameNum = 1);
            ~MovieClip();
            
            int totalFrames();
            int currentFrame();
            
            void addFrameObject(int frameNum, DisplayObject* child);
            
            //virtual void addFrameSequence(string dirPath, string fileName, int numOfDigits, string fileExtension, int numOfFiles);
            //virtual void addFrame(ofImage& image);
            //virtual void addFrame(unsigned char* pixels, int w, int h, int imageType);
            
            void play();
            void stop();
            void gotoAndPlay(int frameNum);
            void gotoAndStop(int frameNum);
            void nextFrame();
            void prevFrame();

### display/Sprite ###
    void update();  
    void draw();

    float width();
    void width(float value);  
    float height();
    void height(float value);
        
    float scaleX();
    void scaleX(float value);
    float scaleY();
    void scaleY(float value);
        
    float alpha();
    void alpha(float value);
        
    Graphics* graphics();
        
    //TODO
    Sprite* client;
    Sprite* _hitArea;
    Sprite* hitArea();
    void hitArea(Sprite* value);
        
    bool hitTestPoint(float x, float y, bool shapeFlag = false);
        
    void useHandCursor(bool value);
    bool useHandCursor();  
    void startDrag(bool lockCenter = false, Rectangle* bounds = NULL);
    void stopDrag();

### display/DisplayObjectContainer ###
            void update();
            void draw();
            
            bool mouseChildren();
            void mouseChildren(bool value);
            int numChildren();
            bool contains(DisplayObject* child);
            
            DisplayObject* stage();
            void stage(DisplayObject* value);
            
            DisplayObject* addChild(DisplayObject* child);
            DisplayObject* addChild(DisplayObject* child, int x, int y);
            DisplayObject* addChildAt(DisplayObject* child, int index);
            DisplayObject* removeChild(DisplayObject* child);
            DisplayObject* removeChildAt(int index);
            void removeAllChildren();
            
            DisplayObject* getChildAt(int index);
            DisplayObject* getChildByName(std::string name);
            int getChildIndex(DisplayObject* child);
            std::vector<DisplayObject*> getObjectsUnderPoint(ofPoint point);
            
            void setChildIndex(DisplayObject* child, int index);
            void swapChildren(DisplayObject* child1, DisplayObject* child2);
            void swapChildrenAt(int index1, int index2);

### display/InteractiveObject ###
            void drop(ofDragInfo& info);

            bool mouseEnabled();
            void mouseEnabled(bool value);
            
            bool buttonMode();
            void buttonMode(bool value);
            
            bool doubleClickEnabled();
            void doubleClickEnabled(bool value);
            
            bool mouseUpOutside();
            void mouseUpOutside(bool value);
            
            bool isMouseOver();
            bool isRollOver();
            bool isMouseDown();
            bool isFocus();

### display/BitmapData ###
            void setup();
            void update();
            
            bool transparent();
            
            float width();
            void width(float value);
            float height();
            void height(float value);
            
            //void applyFilter(BitmapData* sourceBitmapData, Rectangle* sourceRect, ofPoint* destPoint, BitmapFilter filter);
            
            BitmapData clone();
            
            //Object compare(BitmapData* otherBItmapData);
            
            //copyChannel();
            
            //copyPixels()
            
            void dispose();
            
            //void draw(IBitmapDrawable source, Matrix matrix = NULL, ColorTransform colorTransform = NULL, string blendMode = NULL, Rectangle* clipRect = NULL, bool smoothing = false);
            
            void draw(ofImage& source);
            
            void fillRect(Rectangle rect, int color);
            
            void floodFill(int x, int y, int color);
            
            //Rectangle* generateFilterRect(Rectangle* sourceRect, BitmapFilter filter);
            
            int getPixel(int x, int y);
            int getPixel32(int x, int y);
            
            //ByteArray getPixels(Rectangle* rect);
            
            //void setPixel(int x, int y, int color);
            
            //hitTest();

### display/Bitmap ###
            Bitmap(BitmapData* bitmapData, std::string pixelSnapping = "auto", bool smoothing = false);
            Bitmap(ofImage* image);
            Bitmap(ofFbo* fboImage);
            ~Bitmap();
            
            void draw();
            //virtual ofTexture& getTextureReference();

### display/Graphics ###
            Graphics();
            ~Graphics();
            
            void lineStyle(float thickness, int color = 0, float alpha = 1.0);
            
            void beginFill(int color, float alpha = 1.0);
            void endFill();
            
            //void beginGradientFill(string type, vector<int> colors, vector<float> alphas, vector<float> ratios, Matrix matrix = NULL, string spreadMethod = "pad", string interpolationMethod = "rgb", float focalPointRatio = 0);
            //void curveTo(float controlX, float controlY, float anchorX, float anchorY);
            
            void drawCircle(float x, float y, float radius);
            void drawEllipse(float x, float y, float width, float height);
            void drawRect(float x, float y, float width, float height);
            void drawRoundRect(float x, float y, float width, float height, float radius);
            //void lineStyle(foat thickness, int color = 0, float alpha = 1.0, bool pixelHinting = false, string scaleMode = "normal", string caps = NULL, string joints = NULL, float miterLimit = 3);
            
            //void lineStyle(float thickness, int color = 0, float alpha = 1.0, bool pixelHinting = false, string scaleMode = "normal", string caps = NULL, string joints = NULL, float miterLimit = 3);
            
            void lineTo(float x, float y);
            void moveTo(float x, float y);
            
            void clear();
            
            void smoothing(bool value);
            bool smoothing();
### display/Shape ###
            Shape();
            ~Shape();
        
            void update();
            void draw();
            
            float alpha();
            void alpha(float value);
### display/DisplayObject ###
            void setup();
            void update();
            void draw();
            
            string name();
            void name(std::string value);
            
            DisplayObject* stage();
            void stage(DisplayObject* value);
            
            DisplayObject* parent();
            void parent(DisplayObject* value);
            
            DisplayObject* mask();
            void mask(DisplayObject* value);
        
            float x();
            void x(float value);
            
            float y();
            void y(float value);
            
            float z();
            void z(float value);
        
            float width();
            void width(float value);
            
            float height();
            void height(float value);
        
            //const float& scale();
            //void scale(float value);
            
            float scaleX();
            void scaleX(float value);
            
            float scaleY();
            void scaleY(float value);
            
            float scaleZ();
            void scaleZ(float value);
        
            float rotation();
            void rotation(float value);
            
            float rotationX();
            void rotationX(float value);
            
            float rotationY();
            void rotationY(float value);
            
            float rotationZ();
            void rotationZ(float value);
        
            float alpha();
            void alpha(float value);
            //const float& compoundAlpha();
            
            bool visible();
            void visible(bool value);
            
            int blendMode();
            void blendMode(int value);
            
            int level();
            void level(int value);
            
            const Matrix& matrix();
            void matrix(const Matrix& mat);
            
            const Matrix& concatenatedMatrix();
            
            Rectangle getRect(DisplayObject* targetCoordinateSpace);
            
            bool hitTestObject(DisplayObject* obj);
            bool hitTestPoint(float x, float y, bool shapeFlag = false);
            
            ofPoint	globalToLocal(const ofPoint& point);
            
            ofPoint	globalToLocal3D(const ofPoint& point);
            
            ofPoint	local3DToGlobal(const ofPoint& point);
            
            ofPoint	localToGlobal(const ofPoint& point);
            
            //	TODO :: cacheAsBitmap - maybe this can be an FBO?
            //	TODO :: transform :: http://livedocs.adobe.com/flex/3/langref/flash/geom/Transform.html
            //	TODO :: events - added, addedToStage, enterFrame, exitFrame, frameConstructed, removed, removedFromStage, render
            
            virtual void transform(const Matrix& mat);
            
            virtual bool smoothing();
            virtual void smoothing(bool value);
        
            virtual int mouseX();
            virtual int mouseY();
### display/BlendMode ###
            //表示オブジェクトの要素カラーの値を背景色に加算し、その際に上限 0xFF を適用します。
            static std::string ADD;
            //表示オブジェクトの各ピクセルのアルファ値を背景に適用します。
            static std::string ALPHA;
            //
            static std::string ALPHA_TEST;
            //表示オブジェクトの要素カラーと背景色のうち暗い方（値が小さい方）の色を選択します。
            static std::string DARKEN;
            //表示オブジェクトの要素カラーと背景色を比較し、2 つの要素カラーのうち明るい方の値から暗い方の値を差し引きます。
            static std::string DIFFERENCE_;
            //表示オブジェクトのアルファ値に基づいて背景を消去します。
            static std::string ERASE;
            //表示オブジェクトの暗さに基づいて、各ピクセルの色を調整します。
            static std::string HARDLIGHT;
            //背景を反転します。
            static std::string INVERT;
            //表示オブジェクトに関する透明度グループを強制的に作成します。
            static std::string LAYER;
            //表示オブジェクトの要素カラーと背景色のうち明るい方（値が大きい方）の色を選択します。
            static std::string LIGHTEN;
            //表示オブジェクトの要素カラーの値と背景色の要素カラーの値を乗算した後、0xFF で割って正規化し、色を暗くします。
            static std::string MULTIPLY;
            //表示オブジェクトは、背景の前に表示されます。
            static std::string NORMAL;
            //背景の暗さに基づいて、各ピクセルの色を調整します。
            static std::string OVERLAY;
            //表示オブジェクトの色の補数（逆）と背景色の補数を乗算して、ブリーチ効果を得ます。
            static std::string SCREEN;
            //シェーダーを使用して、オブジェクト間のブレンドを定義します。
            static std::string SHADER;
            //結果の下限を 0 として、表示オブジェクトの要素カラーの値をその背景色の値から減算します。
            static std::string SUBTRACT;
            static void enable(std::string value);
            static void disable();
            
            static void setup(int width, int height);
            static void draw(ofTexture& blendTgt, int blendMode = 0, int x = 0, int y = 0);
            static void draw(ofTexture& blendTgt, int blendMode, int x, int y, int width, int height);
            
            static void resize(int width, int height);
            
            static void begin();
            static void end();
            
            static std::string blendMode(int blendMode);
            
            static void destroy();