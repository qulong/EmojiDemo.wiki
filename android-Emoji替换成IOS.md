### android Emoji替换成IOS，手机端统一表情样式
1. 网上一个可行办法
> https://www.jianshu.com/p/46fcd46ad901?from=singlemessage(他EmojiFontManger过时了不能用)
> 这个方法是把输入法输入的表情通过表情code码，查找相应的IOS表情，从而实现替换
需要下载一个IOS 表情包；

* 把NotoColorEmoji.ttf  放入项目的aasets文件夹里面
* 1使用方法：MyApplication 的onCreate中初始化 EmojiFontManger.initDefault(getAssets(),"NotoColorEmoji.ttf");
* 2把需要显示emoji的view传入 setFontsTypeface(textview/edittext)
#

public class EmojiFontManger {

    private static EmojiFontManger mInstance;
    private static boolean mIsFontSet = false;
    private Typeface typeface;

    public static void initDefault(AssetManager assets, String defaultFontPath) {
        Typeface defaultFont = Typeface.createFromAsset(assets, defaultFontPath);
        mInstance = new EmojiFontManger(defaultFont);
    }

    public static EmojiFontManger getmInstance() {
        if (mInstance == null) {
            mInstance = new EmojiFontManger();
        }
        return mInstance;
    }

    private EmojiFontManger() {
        this(null);
    }

    private EmojiFontManger(Typeface defTypeface) {
        if (defTypeface == null) {
            mIsFontSet = true;
        }
        this.typeface = defTypeface;
    }

    public Typeface getFont() {
        return typeface;
    }

    public boolean isFontSet() {
        return mIsFontSet;
    }

    public static void setFontsTypeface(TextView tv) {
        EmojiFontManger fontManger = EmojiFontManger.getmInstance();
        if (!fontManger.isFontSet()) {
            tv.setTypeface(fontManger.getFont());
        }
    }
} 
#
2. 其他方法（没试过）
   * https://github.com/rockerhieu/emojicon
   * https://github.com/mabeijianxi/android-expression
   * https://blog.csdn.net/panghaha12138/article/details/72903807



