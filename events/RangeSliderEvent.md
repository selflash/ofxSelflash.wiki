### events/RangeSliderEvent ###
    static string CHANGE
    static string THUMB_DRAG
    static string THUMB_PRESS
    static string THUMB_RELEASE

    RangeSliderEvent(string type)
    ~RangeSliderEvent()

    float minValue()
    float maxValue()
    float range()