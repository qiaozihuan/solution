**关键想法：单纯依靠对几何图形的感受处理这个题比较繁琐，我们考虑利用坐标刻画这个题。**

具体而言，一个三角形 $(x_1,y_1),(x_2,y_2),(x_3,y_3)$ 合法的充要条件可以通过手玩发现是：令 $x_1 < x_2 < x_3$ 之后 $y_2$ 是 $y_1,y_2,y_3$ 的 $\max$ 或者 $\min$。

注意到 $(x_2,y_2)$ 这个点比较特殊，对这个点考虑一下可以发现：以某个点做为 $y$ 最小值或者最大值的三角形只能有至多一个，不然必定会出现内部区域相交。

对于其他的内部区域相交的情形比较难刻画，考虑先不管，我们只用上面的约束分析答案上界。不难发现答案上界就是对于每个点考虑其四个象限内是否有点然后计算一下即可。**观察样例可以发现这个上限好像是对的。**

考虑构造，为了使得三角形之间尽可能不相交，考虑找出每个点左右 $y$ 坐标大于或者小于其的最近的点，手玩一下按照这个办法构造确实不会导致三角形相交，故本题就 $O(n)$ 做完了。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 2e5+114;
array<int,3> P[maxn];
int n;
vector< array<int,3> > vec;
int stk[maxn],tp;
int L[maxn],R[maxn];
void work(){
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>P[i][0]>>P[i][1];
        P[i][2]=i;
    }
    sort(P+1,P+n+1);
    tp=0;
    stk[0]=0;
    for(int i=1;i<=n;i++){
        while(tp>0&&P[stk[tp]][1]>P[i][1]) tp--;
        L[i]=stk[tp];
        stk[++tp]=i;
    }
    tp=0;
    stk[0]=n+1;
    for(int i=n;i>=1;i--){
        while(tp>0&&P[stk[tp]][1]>P[i][1]) tp--;
        R[i]=stk[tp];
        stk[++tp]=i;
    }
    for(int i=1;i<=n;i++){
        if(L[i]!=0&&R[i]!=n+1) vec.push_back({P[L[i]][2],P[i][2],P[R[i]][2]});
    }
    tp=0;
    stk[0]=0;
    for(int i=1;i<=n;i++){
        while(tp>0&&P[stk[tp]][1]<P[i][1]) tp--;
        L[i]=stk[tp];
        stk[++tp]=i;
    }
    tp=0;
    stk[0]=n+1;
    for(int i=n;i>=1;i--){
        while(tp>0&&P[stk[tp]][1]<P[i][1]) tp--;
        R[i]=stk[tp];
        stk[++tp]=i;
    }
    for(int i=1;i<=n;i++){
        if(L[i]!=0&&R[i]!=n+1) vec.push_back({P[L[i]][2],P[i][2],P[R[i]][2]});
    }
    cout<<(int)vec.size()<<"\n";
    for(array<int,3> now:vec){
        cout<<now[0]<<" "<<now[1]<<" "<<now[2]<<"\n";
    }
    vec.clear();
    for(int i=0;i<=n+1;i++){
        P[i][0]=P[i][1]=P[i][2]=0;
    }
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    int t;
    cin>>t;
    while(t--) work();
    return 0;
}
```
