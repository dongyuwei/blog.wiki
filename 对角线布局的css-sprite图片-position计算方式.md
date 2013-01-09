看compass sprite源码，它是正对角线，从上到下计算图片position的。
1. 先计算总体高度和宽度（不加margin间隔情况下，sprite宽度等于各个小图标的宽度之和；sprite高度等于各个小图标的高度之和）；
2. 从 **左下角向右上角** ，逐个排列小图标，并且计算其left和top属性值。
3. 明白布局原理了，代码实现就很简单了，如下：
```
def calculate_diagonal_dimensions
          @width = @images.inject(0) {|sum, img| sum + img.width}
          @height = @images.inject(0) {|sum, img| sum + img.height}
        end
        
        def calculate_diagonal_positions
          previous = nil
          @images.each_with_index do |image, index|
            if previous.nil?
              previous = image
              image.top = @height - image.height
              image.left = 0
              next
            end
            image.top = previous.top - image.height
            image.left = previous.left + previous.width
            previous = image
          end
        end
```