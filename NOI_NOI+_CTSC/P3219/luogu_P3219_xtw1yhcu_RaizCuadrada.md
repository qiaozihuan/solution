玄学题解......

## 思路

如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/87w9ni2k.png?x-oss-process=image/resize,m_lfit,h_300,w_300)

我们可以看到无论是紫色三角形，还是绿色梯形，均可以划分为无数的梯形（三角形顶部可以看做是上底为一个点的梯形）（可以使用积分理解）。

因此我们可以从这里入手：

统计这些梯形的下底与上底，利用梯形面积公式：

$$\frac{(a+b)\times h}{2}$$

求出每一个梯形的面积，答案即为所有梯形的面积之和。

求面积从下向上做扫描线即可。

具体见代码：

```cpp
#include <bits/stdc++.h>
#define int long long //十年OI一场空, __________
using namespace std;
int n,maxy,ans,num[2000005],x[10005],d[10005],mx[2000005];
vector<int>p[2000005];
signed main(){
    cin>>n;
    for(int i=1,y;i<=n;i++){
        cin>>x[i]>>y>>d[i];
        maxy=max(maxy,y+d[i]); //取最大的 y
        p[y].push_back(i); //存每一个以当前 y 作为底的三角形编号
    }
    int line=0; //上一个 y 对应的线段交长度 (梯形的底)
    for(int i=0;i<=maxy;i++){
        ans+=line+line-num[i]; //上一个 y 减去线段减少的长度加起来即为当前梯形面积 (因为是等腰三角形, 高度的变化和线段的减少相等)
        line-=num[i]; //更新当前底的长度
        for(int id:p[i]){ //枚举每一个以当前 y 为底的三角形
            for(int len=0;len<d[id];len++){ //与三角形左边 x 的距离
                int col=x[id]+len; //利用三角形恢复正常 x 坐标
                int new_h=i+d[id]-len; //因为是等腰三角形两边相等可以从 x 方向直接挪到 y 方向, 算出当前条件下的 y 方向的高度 h
                if(new_h>mx[col]) { //如果当前高度大于当前 x 位置的最高高度则更新
                    if(mx[col]<=i)line++; //如果最高高度都比当前的 y 位置小, 则更新底边长度
                    num[mx[col]]--;
                    mx[col]=new_h;
                    num[new_h]++; //相当于差分, 维护变化量
                }
            }
        }
    }
    printf("%.1lf\n",ans*1.0/2); //按题意输出答案
    return 0; //完结撒花
}
```
