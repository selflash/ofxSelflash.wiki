### display/MovieClip ###
    MovieClip(int maxFrameNum = 1)
    ~MovieClip()

    int totalFrames()
    int currentFrame()

    void addFrameObject(int frameNum, DisplayObject* child)

    void addFrameSequence(string dirPath, string fileName, int numOfDigits, string fileExtension, int numOfFiles)
    void addFrame(ofImage& image)
    void addFrame(unsigned char* pixels, int w, int h, int imageType)

    void play()
    void stop()
    void gotoAndPlay(int frameNum)
    void gotoAndStop(int frameNum)
    void nextFrame()
    void prevFrame()