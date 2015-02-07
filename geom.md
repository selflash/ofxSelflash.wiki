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

### geom/Matrix ###
    Matrix()
    Matrix(const float& a, const float& b, const float& c, const float& d, const float& tx, const float& ty)
    ~Matrix()
    
    void set(Matrix& matrix)
    void set(const float& a, const float& b, const float& c, const float& d, const float& tx, const float& ty)
    
    float a() const
    void a(const float& value)

    float b() const
    void b(const float& value)

    float c() const
    void c(const float& value)

    float d() const
    void d(const float& value)

    float tx() const
    void tx(const float& value)

    float ty() const
    void ty(const float& value)

    bool isEqual(Matrix& matrix)
    
    static Matrix interpolate(Matrix& mat1, Matrix& mat2, const float& p)

    void identity()
    void transformPoint(ofPoint& p) const
    void concat(const Matrix& m)
    Matrix& invert()
    Matrix& clone()

    const float determinant()
    
    void setScaleRotation(float sx, float sy, float angle)

    const float scaleX()
    void scaleX(float value)

    const float scaleY()
    void scaleY(float value)

    void scale(float sx, float sy)

    const float rotation()
    void rotate(const float& angle)

### geom/Particle2D ###

### geom/Rectangle ###
    Rectangle(float x = 0, float y = 0, float width = 0, float height = 0)
    ~Rectangle()
    
    float x() const
    void x(float value)
    
    float y() const
    void y(float value)
    
    float left() const
    void left(float value)
    
    float right() const
    void right(float value)
    
    float top() const
    void top(float value)
    
    float bottom() const
    void bottom(float value)
    
    ofPoint& topLeft() const
    void topLeft(ofPoint& value)

    ofPoint& bottomRight() const
    void bottomRight(ofPoint& value)

    float size()
    
    float width()
    void width(float value)
    
    float height()
    void height(float value)
    
    bool isNull() const
    bool pointTest(float x, float y)

    bool isChanged()

### geom/Transform ###
    ColorTransform colorTransform
    ColorTransform concatenatedColorTransform
    Matrix concatenatedMatrix
    Matrix matrix
    Matrix matrix3D
    Rectangle* pixelBounds

	Transform()
	~Transform()
