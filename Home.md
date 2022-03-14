# a simple pageView for swiftUI
一个简洁的swiftUI翻页示例

示例中只有两种格式，下划线模式(bottom)和覆盖模式(cover)
# bottom
![Mar-14-2022 10-09-39](https://user-images.githubusercontent.com/12652792/158093424-a1f1e24e-2d9e-465c-844a-089e17a568fd.gif)

# cover
![Mar-14-2022 10-15-24](https://user-images.githubusercontent.com/12652792/158093742-83db6e53-7d48-4fee-a733-463c9423be7c.gif)

`  var body: some View {
      VStack(spacing:0) {
         ZStack {
            Rectangle()
               .fill(Color.blue)
               .frame(width: bounds[selectedIndex].size.width, height: indicatorStyle == .bottom ? 2 : 40)
               .position(x: bounds[selectedIndex].midX, y: indicatorStyle == .bottom ? 39 : 20)
               .animation(bounds.count == 0 ? .none : .easeInOut(duration: 0.3))
            GeometryReader { reader in
               HStack(alignment: .center,spacing:0) {
                  ForEach(0..<names.count) { i in
                     GeometryReader { geo in
                        Button {
//                           withAnimation(.easeInOut(duration: 1)) {
                              selectedIndex = i
//                           }
                        } label: {
                           VStack(alignment: .center) {
                              Text("\(names[i])")
                                 .foregroundColor(selectedIndex == i ? selectedColor : color)
                                 .font(selectedIndex == i ? selectedFont : font)
                                 .frame(height:40)
                           }
                        }
                        .frame(width: reader.size.width * ( 1.0 / CGFloat(names.count)))
                        .preference(key: FSPageViewPrefrenceKey.self, value: [FSPageViewPreferenceData(index:i,rect: geo.frame(in: .named("FSHStack")))])
                     }
                  }
               }
            }
         }
         .background(background)
         .coordinateSpace(name: "FSHStack")
         .onPreferenceChange(FSPageViewPrefrenceKey.self) { value in
            for p in value {
               self.bounds[p.index] = p.rect
            }
         }
         .frame(height:40)
         TabView(selection: $selectedIndex){
            content()
         }
         .tabViewStyle(.page(indexDisplayMode: .never))
      }
      .onAppear {
         selectedIndex = 0
      }
   }`
