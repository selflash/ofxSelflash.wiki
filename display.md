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
            virtual void update();
            virtual void draw();
            
            bool mouseChildren();
            void mouseChildren(bool value);
            int numChildren();
            virtual bool contains(DisplayObject* child);
            
            virtual DisplayObject* stage();
            virtual void stage(DisplayObject* value);
            
            virtual DisplayObject* addChild(DisplayObject* child);
            virtual DisplayObject* addChild(DisplayObject* child, int x, int y);
            virtual DisplayObject* addChildAt(DisplayObject* child, int index);
            virtual DisplayObject* removeChild(DisplayObject* child);
            virtual DisplayObject* removeChildAt(int index);
            virtual void removeAllChildren();
            
            virtual DisplayObject* getChildAt(int index);
            virtual DisplayObject* getChildByName(std::string name);
            virtual int getChildIndex(DisplayObject* child);
            virtual std::vector<DisplayObject*> getObjectsUnderPoint(ofPoint point);
            
            virtual void setChildIndex(DisplayObject* child, int index);
            virtual void swapChildren(DisplayObject* child1, DisplayObject* child2);
            virtual void swapChildrenAt(int index1, int index2);

### display/InteractiveObject ###
            virtual void drop(ofDragInfo& info);

            virtual bool mouseEnabled();
            virtual void mouseEnabled(bool value);
            
            virtual bool buttonMode();
            virtual void buttonMode(bool value);
            
            virtual bool doubleClickEnabled();
            virtual void doubleClickEnabled(bool value);
            
            virtual bool mouseUpOutside();
            virtual void mouseUpOutside(bool value);
            
            virtual bool isMouseOver();
            virtual bool isRollOver();
            virtual bool isMouseDown();
            virtual bool isFocus();

### display/BitmapData ###
            virtual void setup();
            virtual void update();
            
            bool transparent();
            
            virtual float width();
            virtual void width(float value);
            virtual float height();
            virtual void height(float value);
            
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
            
            virtual void draw();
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
        
            virtual void update();
            virtual void draw();
            
            virtual float alpha();
            virtual void alpha(float value);
### display/DisplayObject ###
            virtual void setup();
            virtual void update();
            virtual void draw();
            
            virtual std::string name();
            virtual void name(std::string value);
            
            virtual DisplayObject* stage();
            virtual void stage(DisplayObject* value);
            
            virtual DisplayObject* parent();
            virtual void parent(DisplayObject* value);
            
            virtual DisplayObject* mask();
            virtual void mask(DisplayObject* value);
        
            virtual float x();
            virtual void x(float value);
            
            virtual float y();
            virtual void y(float value);
            
            virtual float z();
            virtual void z(float value);
        
            virtual float width();
            virtual void width(float value);
            
            virtual float height();
            virtual void height(float value);
        
            //const float& scale();
            //void scale(float value);
            
            virtual float scaleX();
            virtual void scaleX(float value);
            
            virtual float scaleY();
            virtual void scaleY(float value);
            
            virtual float scaleZ();
            virtual void scaleZ(float value);
        
            virtual float rotation();
            virtual void rotation(float value);
            
            virtual float rotationX();
            virtual void rotationX(float value);
            
            virtual float rotationY();
            virtual void rotationY(float value);
            
            virtual float rotationZ();
            virtual void rotationZ(float value);
        
            virtual float alpha();
            virtual void alpha(float value);
            //const float& compoundAlpha();
            
            virtual bool visible();
            virtual void visible(bool value);
            
            virtual int blendMode();
            virtual void blendMode(int value);
            
            virtual int level();
            virtual void level(int value);
            
            virtual const Matrix& matrix();
            virtual void matrix(const Matrix& mat);
            
            virtual const Matrix& concatenatedMatrix();
            
            virtual Rectangle getRect(DisplayObject* targetCoordinateSpace);
            
            virtual bool hitTestObject(DisplayObject* obj);
            
            virtual bool hitTestPoint(float x, float y, bool shapeFlag = false);
            
            virtual ofPoint	globalToLocal(const ofPoint& point);
            
            virtual ofPoint	globalToLocal3D(const ofPoint& point);
            
            virtual ofPoint	local3DToGlobal(const ofPoint& point);
            
            virtual ofPoint	localToGlobal(const ofPoint& point);
            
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