# a simple pageView for swiftUI
一个简洁的swiftUI翻页示例

示例中只有两种格式，下划线模式(bottom)和覆盖模式(cover)
# bottom
![Mar-14-2022 10-09-39](https://user-images.githubusercontent.com/12652792/158093424-a1f1e24e-2d9e-465c-844a-089e17a568fd.gif)

# cover
![Mar-14-2022 10-15-24](https://user-images.githubusercontent.com/12652792/158093742-83db6e53-7d48-4fee-a733-463c9423be7c.gif)

# 核心代码       
`   TabView(selection: $selectedIndex){  

        content()  

    }
         .tabViewStyle(.page(indexDisplayMode: .never))
`
TabView不仅仅是tab控制器，也能实现分页控制，在UIKit也是这样。需要注意的是tabViewStyle，设置好属性就行