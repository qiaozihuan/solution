>模板题一定要有详细的题解。

## 前置知识
这里会的可以自行跳过。

::::info[向量]
这玩意是高中数学必修二的。

在平面上，向量可以理解为**带有方向和大小的线段**。

给定两个点 $A(x_A,y_A)$ 和 $B(x_B,y_B)$，从 $A$ 指向 $B$ 的向量记作：

$$
\vec{AB} = (x_B - x_A,\ y_B - y_A)
$$

这个括号里的两个数分别叫做向量的**水平分量**和**竖直分量**。

向量有两个基本属性：
- **模长**：$|\vec{AB}| = \sqrt{(x_B-x_A)^2 + (y_B-y_A)^2}$，其实就是 $A$ 到 $B$ 的直线距离。
- **方向**：这由两个分量的比值决定。
::::

::::info[向量叉积]
这玩意是高中选修二的。

在二维平面上，给定三个点 $A(x_A,y_A),\ B(x_B,y_B),\ C(x_C,y_C)$，可以构造两个向量：
- $\vec{AB} = (x_B-x_A,\ y_B-y_A)$；
- $\vec{AC} = (x_C-x_A,\ y_C-y_A)$。

这两个向量的**叉积**定义为：

$$
\vec{AB} \times \vec{AC} = (x_B-x_A)(y_C-y_A) - (y_B-y_A)(x_C-x_A)
$$

叉积的结果是**一个常量**，**不是向量！不是向量！**

这个常量的绝对值等于以 $\vec{AB}$ 和 $\vec{AC}$ 为邻边的**平行四边形的面积**。

::::

::::info[凸包（Andrew 算法）]
我只会 Andrew 算法，所以 Andrew 算法很牛！

我们注意到一个很好的东西，对于平面上点集的最远点对的两个端点，一定在点集的凸包上！

这决定了很多，注意到内部点不可能成为最远点对的一端。因此，我们只需要在凸包的顶点中寻找答案。


### 预处理

将所有点以 $x$ 坐标为第一关键字，$y$ 坐标为第二关键字从小到大排序。

### 构造凸包

对于下凸壳，从左到右遍历排序后的点。用一个栈维护当前下凸壳的顶点。当遍历到点 $i$ 时，栈顶两个点记为 $A$ 和 $B$。计算叉积 $cross(A, B, i)$：
- 若 $cross(A, B, i)\le 0$，说明 $B$ 是凹点，把 $B$ 弹出栈。
- 若 $cross(A, B, i)> 0$，说明这个点可能是最终点集中的一个，所以将 $i$ 压入栈。
  
```
rep(i,1,n){
    while(top>=2&&cross(a[st[top-1]],a[st[top]],a[i])<=0)--top;
    st[++top]=i;
}
```

这样一直走到最右边的点，下凸壳就完成了。

---



对于上凸壳，类似地，从右向左遍历。保持下凸壳的最后一个点不动，用同样的方法维护栈。

注意此时条件加上 `top > k`，防止把已经求好的下凸壳的点弹出去。

```
per(i,1,n-1){
    while(top>k&&cross(a[st[top-1]],a[st[top]],a[i])<=0)--top;
    st[++top]=i;
    }
```

---



去掉首尾重合的那个点，剩下按逆时针顺序排列的点就都是凸包的顶点啦！
::::

## 算法介绍
我们通过求凸包的算法，已经有了凸包的 $m$ 个顶点 $p_1, p_2, \dots, p_m$。

想象用两条互相平行的直线同时夹住凸包。让其中一条与凸包的一条边重合，另一条必然在凸包对面与某一个顶点 $p_j$ 恰好接触。

此时 $p_j$ 就是到边 $p_i p_{i+1}$ 距离最远的顶点。当我们让这条边沿着凸包逆时针旋转时，对面最远的顶点 $j$ 也会跟着单向移动。

对于固定边 $p_i p_{i+1}$，判断顶点 $p_{j+1}$ 是否比 $p_j$ 离这条边更远，直接比较它们与这条边构成的三角形的面积：

若 $cross(p_i, p_{i+1}, p_j) < cross(p_i, p_{i+1}, p_{j+1})$，说明 $p_{j+1}$ 更远，$j$ 前进一位，继续比较下一个。

当 $j$ 不能再前进时，$(p_i, p_j)$ 和 $(p_{i+1}, p_j)$ 这两对点都有可能是当前找到的最远点对。分别计算它们距离的平方，更新全局最大值。

好的我们做完了。

---
::::info[小小技巧]
  我们发现凸包上的点构成一个环，这一点都不方便去求。

  所以我们可以破环成链！

  ~~好吧我知道大家肯定都会这种低级技巧。~~
::::

## 算法正确性
应该主要就这两个问题要证。
::::info[ 为什么 $j$ 是单调的？]

重要性质：**凸包是凸的**。

我们考虑进行反证。当边 $p_i p_{i+1}$ 逆时针旋转到 $p_{i+1} p_{i+2}$ 的时候，对面最远的那个顶点如果往回退，凸包在那个位置就凹进去。

因为刚才的性质，所以这绝对不可能！

所以 $j$ 只会单调往前，整个过程中最多走 $2m$ 步。
::::

::::info[ 为什么找的点对不漏？]

假设全局最远点对是 $(A, B)$，它俩肯定都在凸包上。

旋转卡壳的过程中，两条平行线夹着凸包。当我们把贴着边的那条线转一整圈，显然至少有一个时刻，$A$ 正好在贴着边的那条线上，而 $B$ 恰好是另一条线切着的那个最远顶点。

在这个时刻，$B$ 就是当前边的最远顶点 $p_j$，而 $A$ 要么是 $p_i$ 要么是 $p_{i+1}$。所以 $(A, B)$ 一定会被我们查到，要么是 $(p_i, p_j)$，要么是 $(p_{i+1}, p_j)$。

所以遍历完所有边之后，最远点对一定被找出来了。
::::

---


## 代码
进行一个代码的放送。
::::success[100pts]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define rep(i,l,r) for(int i=l;i<=r;++i)
#define per(i,l,r) for(int i=r;i>=l;--i)
struct Node{int x,y,id;}a[500010];
int n,st[1000010],top;
bool cmp(Node u,Node v){return u.x==v.x?u.y<v.y:u.x<v.x;}
int cross(Node u,Node v,Node w){return (v.x-u.x)*(w.y-u.y)-(v.y-u.y)*(w.x-u.x);}
int dis(Node u,Node v){return (u.x-v.x)*(u.x-v.x)+(u.y-v.y)*(u.y-v.y);}
void solve(){
    cin>>n;
    rep(i,1,n){cin>>a[i].x>>a[i].y;a[i].id=i-1;}
    sort(a+1,a+n+1,cmp);
    
    // 下凸壳
    top=0;
    rep(i,1,n){
        while(top>=2&&cross(a[st[top-1]],a[st[top]],a[i])<=0)--top;
        st[++top]=i;
    }
    
    // 上凸壳
    int k=top;
    per(i,1,n-1){
        while(top>k&&cross(a[st[top-1]],a[st[top]],a[i])<=0)--top;
        st[++top]=i;
    }
    
    if(top>1)--top;
    int m=top;
    
    // 神秘特判
    if(m==1){cout<<"0 1\n";return;}
    if(m==2){cout<<a[st[1]].id<<' '<<a[st[2]].id<<'\n';return;}

    // 破环成链
    rep(i,1,m)st[m+i]=st[i];

    // 最远点对
    int j=2,ansx=a[st[1]].id,ansy=a[st[2]].id;
    int mx=dis(a[st[1]],a[st[2]]);
    rep(i,1,m){
        while(j+1<i+m&&cross(a[st[i]],a[st[i+1]],a[st[j]])<cross(a[st[i]],a[st[i+1]],a[st[j+1]]))++j;
        int d=dis(a[st[i]],a[st[j]]);
        if(d>mx)mx=d,ansx=a[st[i]].id,ansy=a[st[j]].id;
        d=dis(a[st[i+1]],a[st[j]]);
        if(d>mx)mx=d,ansx=a[st[i+1]].id,ansy=a[st[j]].id;
    }
    cout<<ansx<<' '<<ansy<<'\n';
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    int t;cin>>t;
    while(t--)solve();
    return 0;
}
```

::::

## 结语/题外话
笑点：旋转卡壳有 $2^4$ 种读法。

感谢阅读，完结撒花！
