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

            virtual void update();
            virtual void draw();
            
            virtual float width();
            virtual void width(float value);
            
            virtual float height();
            virtual void height(float value);
        
            virtual float scaleX();
            virtual void scaleX(float value);
            
            virtual float scaleY();
            virtual void scaleY(float value);
        
            virtual float alpha();
            virtual void alpha(float value);
        
            virtual Graphics* graphics();
        
            //TODO
            Sprite* client;
            Sprite* _hitArea;
            Sprite* hitArea();
            void hitArea(Sprite* value);
        
            virtual bool hitTestPoint(float x, float y, bool shapeFlag = false);
        
            virtual void useHandCursor(bool value);
            virtual bool useHandCursor();
            
            //void startDrag(bool lockCenter = false, Rectangle bounds = NULL);
            virtual void startDrag(bool lockCenter = false, Rectangle* bounds = NULL);
            virtual void stopDrag();

### display/DisplayObjectContainer ###
### display/InteractiveObject ###
### display/BitmapData ###
### display/Bitmap ###
### display/Graphics ###
### display/Shape ###
### display/DisplayObject ###
### display/BlendMode ###
