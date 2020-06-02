# 使用方法

```xml
<RCoordinatorLayout>
    <!--背景层-->
    <FrameLayout
        app:layout_behavior="com.angcyo.behavior.linkage.LinkageScaleBehavior">
    </FrameLayout>
    <!--内容层-->
    <RecyclerView
        app:layout_behavior="com.angcyo.behavior.refresh.RefreshContentBehavior">
    </RecyclerView>
    <!--标题栏-->
    <TitleBar
        app:layout_behavior="com.angcyo.behavior.linkage.LinkageGradientTitleBehavior">
    </TitleBar>
    <!--阴影线-->
    <TitleLine
        app:layout_behavior="com.angcyo.behavior.linkage.LinkageTitleLineBehavior">
    </TitleLine>
</RCoordinatorLayout>
```

可配置的属性:

```xml
<declare-styleable name="LinkageScaleBehavior_Layout">
    <attr name="layout_enable_height_effect" format="boolean" />
    <attr name="layout_enable_scale_effect" format="boolean" />
    <attr name="layout_scale_max_height" format="dimension" />
    <attr name="layout_scale_factor" format="float" />
    <attr name="layout_max_scale" format="float" />
    <attr name="layout_scale_threshold" format="float" />
    <attr name="layout_scale_view_id" format="reference" />
</declare-styleable>
```

这种方式实现的`背景层放大`, 背景不支持touch事件, 并且`内容层`需要在头部放一个透明高度的`layout`.