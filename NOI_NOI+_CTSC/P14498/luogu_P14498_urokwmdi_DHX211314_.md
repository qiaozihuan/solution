## 题意
给定 $N$ 个二维平面上的不同点 $p_1,p_2,\cdots,p_N$。\
存在唯一的排列 $q_1,q_2,\cdots,q_N$ 满足：
> 对任意三元组 $i < j < k$，都有：
> $$
> \text{dist}(q_i,q_k) > \max \big(\text{dist}(q_i,q_j),\text{dist}(q_j,q_k)\big)
> $$

要求输出这条路径的总长度：$\sum_{i=1}^{N-1} \text{dist}(q_i,q_{i+1})$。

## 思路
设 $q_A$ 和 $q_B$ 是所有点中欧几里得距离最大的一对。\
可以证明：$q_A$ 和 $q_B$ 一定是路径的两个端点（即 $q_1$ 和 $q_N$）。

:::info[反证法证明]
假设 $q_A$ 不是端点，那么一定可以找到一点 $q_C$ 满足 $C < A < B$。那么根据上述式子，可以得到 $\text{dist}(q_C,q_B) > \text{dist}(q_A,q_B)$。这与初始假设矛盾，所以 $q_A$ 是端点。\
同理，$q_B$ 也是端点。
:::

然后我们可以使用一个计算几何的经典结论：最远点对一定在凸包上！

:::info[简要证明]
凸包是包含所有点的最小凸集。任何内点都可以表示为边界点的凸组合。

而距离函数 $|x - y|$ 在固定 $y$ 时关于 $x$ 是严格凸的。

所以若 $A$ 是内点，则 $ |A - B| < \max_{P \in \text{CH}}|P - B|$，矛盾。

因此：**最远点对必在凸包上**。
:::

既然最远点对在凸包上，我们可以考虑使用**旋转卡壳**找最远点对：
1. 使用 Andrew 算法构造点集的凸包。
2. 在凸包上运行**旋转卡壳**找直径。

现在我们已经找到最远点对 $A$ 和 $B$，它们定义了一个方向向量：
$$
\vec{v} = \overrightarrow{AB} = (B.x - A.x,B.y - A.y)
$$
接下来，考虑使用**投影排序**确定中间点的顺序：\
我们将每个点 $P_i$ 投影到向量 $\vec{v}$ 上，计算其带符号的投影长度（通过点积）：
$$
\text{pro}_v(P_i) = \vec{v} \cdot (\vec{P_i} - \vec{A}) = (P_i.x - A.x) \cdot v_x + (P_i.y - A.y) \cdot v_y
$$
然后按照这个投影值从小到大排序。

:::info[为什么要使用投影排序]
- 投影小 $\rightarrow$ 靠近 $A$。
- 投影大 $\rightarrow$ 靠近 $B$。
- 排序后形成一条从 $A$ 到 $B$ 的“单向路径”。

更重要的是：这种排序方式能很好地满足题目中的三元组条件！
:::

接下来放出完整代码：
:::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
struct node{
    int x,y;
    bool operator<(const node& p)const{
        return x<p.x||(x==p.x&&y<p.y);
    }
    bool operator==(const node& p)const{
        return x==p.x&&y==p.y;
    }
};
int cross(node a,node b,node c){
	return (b.x-a.x)*(c.y-a.y)-(b.y-a.y)*(c.x-a.x);
}
int dist(node a,node b){
    int dx=a.x-b.x,dy=a.y-b.y;
    return dx*dx+dy*dy;
}
double dis(node a,node b){
    return sqrt((double)dist(a,b));
}
vector<node> gett(vector<node> r){//构造凸包 
    int n=r.size();
    if(n<=1) return r;
    sort(r.begin(),r.end());
    vector<node> h(2*n);
    int k=0;
    for(int i=0;i<n;i++){
        while(k>=2&&cross(h[k-2],h[k-1],r[i])<=0) k--;
        h[k++]=r[i];
    }
    for(int i=n-2,t=k+1;i>=0;i--){
        while(k>=t&&cross(h[k-2],h[k-1],r[i])<=0) k--;
        h[k++]=r[i];
    }
    h.resize(k-1);
    return h;
}
pair<int,int> solve(vector<node> h){//旋转卡壳找最远点对 
    int m=h.size(),k=1;
    if(m==2) return {0,1};
    while(dist(h[m-1],h[(k+1)%m])>dist(h[m-1],h[k])) k++;
    int xi=0,xj=k,maxx=dist(h[0],h[k]);
    for(int i=0,j=k;i<=k&&j<m;i++){
        while(j<m&&dist(h[i],h[j])<=dist(h[i],h[(j+1)%m])){
            j++;
            if(dist(h[i],h[j%m])>maxx){
                maxx=dist(h[i],h[j%m]);
                xi=i;xj=j%m;
            }
        }
        if(dist(h[i],h[j%m])>maxx){
            maxx=dist(h[i],h[j%m]);
            xi=i;xj=j%m;
        }
    }
    return {xi,xj};
}
signed main(){
    int n;
    cin >> n;
    vector<node> r(n);
    for(int i=0;i<n;i++) cin >> r[i].x >> r[i].y;
    if(n==2){
        cout << fixed << setprecision(15) << dis(r[0],r[1]);
        return 0;
    }
    vector<node> hr=gett(r);
    pair<int,int> rc=solve(hr);
    node r1=hr[rc.first],r2=hr[rc.second];
    int dx=r2.x-r1.x,dy=r2.y-r1.y;
    vector<pair<int,int> > pro;
    for(int i=0;i<n;i++){//投影排序 
        int a=r[i].x-r1.x,b=r[i].y-r1.y;
        int c=a*dx+b*dy; 
        pro.push_back({c,i});
    }
    sort(pro.begin(),pro.end());
    double ans=0.0;
    for(int i=0;i<n-1;i++){
        int a=pro[i].second,b=pro[i+1].second;
        ans+=dis(r[a],r[b]);
    }
    cout << fixed << setprecision(15) << ans;
    return 0;
}
```

:::
