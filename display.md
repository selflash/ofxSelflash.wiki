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
### display/InteractiveObject ###
### display/BitmapData ###
### display/Bitmap ###
### display/Graphics ###
### display/Shape ###
### display/DisplayObject ###
### display/BlendMode ###
