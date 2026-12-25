[题目传送门](https://www.luogu.com.cn/problem/P8879)

### 题目大意
对于两个序列 $a,b$，定义：
$$
\operatorname{unval}(a,b)=\sum_{i=1}^n b_i(b_i-a_i)
$$
现在给定序列 $a$，求一个序列 $b$，满足 $b$ 单调不减，且 $\operatorname{unval}(a,b)$ 的值尽可能小。
### 解题思路
将式子做以下变化：
$$
\operatorname{unval}(a,b)=\sum_{i=1}^n (b_i-\frac{a_i}{2})^2-\frac{a_i^2}{4}
$$
由于右边一项是不会随着 $b$ 变化的，我们现在目标是最小化：
$$
\frac{\sum_{i=1}^n (b_i-a_i')}{n}
$$
其中 $a_i'=\frac{a_i}{2}$。

考虑一个极端情况：$a_i'$ 单调不上升，可以发现原式最小时 $b_i$ 全取相同值：
$$
\operatorname{avg}=\frac{\sum_{i=1}^n a_i'}{n}
$$
现在由于 $a_i'$ 可能不是单调不上升，所以考虑将 $a_i'$ 划分成若干个连续子段，每段的平均值单调上升，
并且区间数尽可能的多。

用 **单调栈** 维护上述过程，栈内是若干个平均值单调增的区间。

当插入一个新区间时，若该区间的平均值比栈顶小，则与栈顶区间合并。

时间复杂度 $O(n)$。

### AC 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef double db;
const int maxn=1e6+3;
int n;
db a[maxn];
struct node{
    db x,y;
}st[maxn];
bool cmp(node u,node v){
    return u.x/u.y>v.x/v.y;
}
int top=0;
int main(){
    cin >> n;
    for (int i=1;i<=n;i++){
        cin >> a[i];
        a[i]/=2;
    }
    for (int i=1;i<=n;i++){
        node cur=(node){a[i],1};
        while (top>0&&cmp(st[top],cur)){
            cur.x+=st[top].x;
            cur.y+=st[top].y;
            top--;
        }
        st[++top]=cur;
    }
    db ans=0;
    for (int i=1;i<=top;i++){
        ans-=st[i].x/st[i].y*st[i].x;
    }
    printf("%.10f\n",ans);
}
```
