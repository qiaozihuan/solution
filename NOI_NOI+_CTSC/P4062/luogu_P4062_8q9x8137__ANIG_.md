[[Code+#1] Yazid 的新生舞会 ](https://www.luogu.com.cn/problem/P4062)

分治。

考虑左端点在 $[l,mid]$，右端点在 $[mid+1,r]$ 中的贡献。

首先有一个性质：以 $n$ 结尾的所有区间的绝对众数构成的集合大小不超过为 $\log n$。

还有一个性质：所有区间 $[a,b](l\le a\le mid,mid<b\le r)$ 的绝对众数构成的集合大小不超过 $2\log n$。

证：

区间 $[l,r]$ 可以拆成 $[l,mid],[mid+1,r]$ 两部分，区间 $[l,r]$ 的绝对众数一定是区间 $[l,mid]$ 或区间 $[mid+1,r]$ 的绝对众数。否则设 $a$ 为实际的绝对众数在区间 $[l,mid]$ 的出现次数，$b$ 为实际绝对众数在区间 $[mid+1,r]$ 的出现次数，则若这个数不是这两个区间的绝对众数，有 $a\le\frac{mid-l+1}2,b\le\frac{r-mid}2$，得到 $a+b\le\frac{r-l+1}{2}$，与这个数是区间 $[l,r]$ 的绝对众数矛盾。

也就是区间 $[l,r]$ 的绝对众数构成的集合就是以 $mid$ 结尾和以 $mid+1$ 开头的并集，也就是 $2\log n$。

枚举区间的左端点 $a$，再枚举绝对众数的值 $k$，看有哪些右端点 $b$，满足 $k$ 在 $[a,b]$ 的出现次数大于 $\frac{b-a+1}2$。

对于每个 $k$，把值等于 $k$ 的下标存到数组 $g$，则 $k$ 在区间 $[a,b]$ 的出现次数为 $c_b-c_a+1$（$c_i$ 表示 $i$ 在 $g$ 中的位置）。

则 $c_b-c_a+1>\frac{b-a+1}2$，解得 $b-2c_b<a-2c_a+1$。

可以对每个 $k$ 分别计算，把 $b$ 按 $b-2c_b$ 排序，统计满足这个不等式的数量即可。
```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
const int N=1e6+5;
int n,p[2*N],wz[2*N],tp;
ll res;
struct node{
    int bh,sm;
    friend bool operator<(node a,node b){
        return a.sm<b.sm;
    }
}g[N];
map<int,int>mk,hs;
void solve(int l,int r){
    if(l==r)return;
    int mid=l+r>>1;
    vector<int>cn;
    solve(l,mid);
    cn.clear();
    for(int i=mid;i>=l;i--){
        mk[p[i]]++;
        if(mk[p[i]]>(mid-i+1)/2)if(!hs[p[i]])cn.push_back(p[i]),hs[p[i]]=1;
    }
    mk.clear();
    for(int i=mid+1;i<=r;i++){
        mk[p[i]]++;
        if(mk[p[i]]>(i-mid)/2)if(!hs[p[i]])cn.push_back(p[i]),hs[p[i]]=1;
    }
    hs.clear();
    mk.clear();
    for(int i=0;i<cn.size();i++){
        int c=cn[i],nw=0,idx=0,mn=1e9,mx=0;
        for(int j=l;j<=r;j++){
            if(j<=mid)mn=min(mn,j-nw-nw+1),mx=max(mx,j-nw-nw+1);
            if(p[j]==c)nw++;
            if(j<=mid)continue;
            g[j]=(node){j,j-2*(nw-1)};
        }
        if(!nw)continue;int ng=nw;
        nw=0;
        sort(g+mid+1,g+r+1);
        g[r+1]=(node){n,1000000000};
        wz[mn-1+n]=mid+1;
        for(int j=mn;j<=mx;j++){
            wz[j+n]=wz[j+n-1];
            while(j>g[wz[j+n]].sm)wz[j+n]++;
        }
        for(int j=l;j<=mid;j++){
            int w=wz[j-nw-nw+1+n]-1;
            res+=w-mid;
            if(p[j]==c)nw++;
        }
    }
    solve(mid+1,r);
}
signed main(){
    cin>>n>>tp;
    for(int i=1;i<=n;i++)scanf("%d",&p[i]);
    solve(1,n);
    cout<<res+n;
}
```
