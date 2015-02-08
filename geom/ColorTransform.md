### geom/ColorTransform ###
    float alphaMultiplier
    float alphaOffset
    float blueMultiplier
    float blueOffset
    unsigned int color
    float greenMultiplier
    float greenOffset
    float redMultiplier
    float redOffset

    ColorTransform(
                   float redMultiplier   = 1,
                   float greenMultiplier = 1,
                   float blueMultiplier  = 1,
                   float alphaMultiplier = 1,
                   float redOffset       = 0,
                   float greenOffset     = 0,
                   float blueOffset      = 0,
                   float alphaOffset     = 0
    )
            
    ~ColorTransform()
            
    void set(const ColorTransform& second)
    void concat(const ColorTransform& second)
    bool isEqual(const ColorTransform& second)
    
    string toString()