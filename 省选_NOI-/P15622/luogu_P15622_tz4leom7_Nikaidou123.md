赛时想出来这道题，以为切掉了，后面才发现写的根本不是 cdq。

update on 2026.10.13：增添了关于排序的部分。

---

我们以 $sum_{i,j}$ 代表 $k\in[0,i]$ 中 $a_k=j$ 的个数，即每个数的前缀和。
那么我们很显然通过枚举，可以做出 $\mathcal O(n^2)$ 的暴力做法。

## 正解

注意到值域很小，我们可以枚举每一个数值作为 __唯一众数__ 时的最大区间长度。

我们以 0 为例，如果 0 是区间 $[l,r]$ 的 __唯一众数__，那么我们显然有：

$$
sum_{r,0}-sum_{l-1,0}>sum_{r,1}-sum_{l-1,1}\\
sum_{r,0}-sum_{l-1,0}>sum_{r,2}-sum_{l-1,2}\\
sum_{r,0}-sum_{l-1,0}>sum_{r,3}-sum_{l-1,3}
$$

此时我们就是要求 $r-l+1$ 的最大值。

我们发现两边是十分对称的，稍微移一下项：

$$
sum_{r,0}-sum_{r,1}>sum_{l-1,0}-sum_{l-1,1}\\
sum_{r,0}-sum_{r,2}>sum_{l-1,0}-sum_{l-1,2}\\
sum_{r,0}-sum_{r,3}>sum_{l-1,0}-sum_{l-1,3}
$$

这就变成了一个三维偏序的问题！
然后就可以用二维线段树、二维树状数组、K-D 树、cdq 分治等算法解决。

有些人可能会问，不是还有一个隐含的条件 $r>l-1$ 吗？其实这并不需要维护，因为当 $r<l-1$ 时，长度是一个负数，这显然不是最优的，我们可以不考虑这一限制。

有一个要注意的点，就是我们要做到严格大于，其他纯数据结构其实都很方便。但是我用的 cdq，还是有一点区别。

用树状数组统计的第三维其实可以直接维护，我们只需要考虑第二维。换句话来讲，就是让
$$
sum_{r,0}-sum_{r,1}=sum_{l-1,0}-sum_{l-1,1}
$$
或者
$$
sum_{r,0}-sum_{r,1}>sum_{l-1,0}-sum_{l-1,1}\\
sum_{r,0}-sum_{r,2}=sum_{l-1,0}-sum_{l-1,2}
$$
时 $l-1$ 排在 $r$ 的后面。其实稍微修改一下排序方式即可。我们想要使这种情况不合法，可以按照第二、三关键字从大到小排序（如沃的代码），这样就可以规避掉不合法的情况。

附上沃的代码：
```cpp
#include<bits/stdc++.h>
using namespace std;

constexpr int N=1e5+5,inf=0x3f3f3f3f;
int n,ans;
int a[N],sum[N][5],id1[N],id2[N];
class node{
public:
    int val1,val2,val3,id;
    inline bool operator < (const node &no) const{
        if(val1!=no.val1) return val1<no.val1;
        if(val2!=no.val2) return val2>no.val2;
        if(val3!=no.val3) return val3>no.val3;
        return id>no.id;
    }
}t[N];
vector<pair<int,int> >p;
int tr[2*N];
int lowbit(int x){ return x&(-x);}
void update(int x,int k){ for(;x<=2*n+1;x+=lowbit(x)) p.push_back({x,tr[x]}),tr[x]=min(tr[x],k);}
int query(int x){ int ans=inf; for(;x;x-=lowbit(x)) ans=min(ans,tr[x]); return ans; }

bool cmp(node x,node y){
    if(x.val1!=y.val1) return x.val1<y.val1;
    return x.id>y.id;
}

inline void cdq(int l,int r){
    if(l>=r) return;
    int mid=(l+r)>>1;
    cdq(l,mid);
    vector<node>v; p.clear();
    for(int i=l;i<=mid;i++) v.push_back({t[i].val2,t[i].val3,t[i].id,0});
    for(int i=mid+1;i<=r;i++) v.push_back({t[i].val2,t[i].val3,t[i].id,1});
    sort(v.begin(),v.end(),cmp);
    for(auto res:v){
        if(res.id==0) update(res.val2+n+1,res.val3);
        else ans=max(ans,res.val3-query(res.val2+n));
    }
    for(int i=p.size()-1;i>=0;i--) tr[p[i].first]=p[i].second;
    cdq(mid+1,r);
}

int main(){
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        sum[i][0]=sum[i-1][0]+(a[i]==0);
        sum[i][1]=sum[i-1][1]+(a[i]==1);
        sum[i][2]=sum[i-1][2]+(a[i]==2);
        sum[i][3]=sum[i-1][3]+(a[i]==3);
    }
    memset(tr,inf,sizeof(tr));
    for(int i=0;i<4;i++){
        ans=0;
        for(int j=0;j<=n;j++){
            id1[j]=j;
            if(i==0) t[j]={sum[j][0]-sum[j][1],sum[j][0]-sum[j][2],sum[j][0]-sum[j][3],j};
            if(i==1) t[j]={sum[j][1]-sum[j][0],sum[j][1]-sum[j][2],sum[j][1]-sum[j][3],j};
            if(i==2) t[j]={sum[j][2]-sum[j][0],sum[j][2]-sum[j][1],sum[j][2]-sum[j][3],j};
            if(i==3) t[j]={sum[j][3]-sum[j][0],sum[j][3]-sum[j][1],sum[j][3]-sum[j][2],j};
        }
        sort(t,t+n+1);
        cdq(0,n);
        cout<<ans<<" ";
    }
}
```
