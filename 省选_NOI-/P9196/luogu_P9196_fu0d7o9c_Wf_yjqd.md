模拟赛题，总算补上一道了。

考场 Trie 树写挂。。

复杂度多一个根号竟成了最优解。

------------

考虑按字典序排序后，相同前缀一定连续。

将所有串翻转后再存一遍，同样用排序处理后缀。

注意要标记正反两种串的对应关系（例如，记录字典序第 $i$ 小的字符串翻转后第 $id_i$ 小），方便下面处理。

其实直接二分（没必要用 Trie 树）就可以快速得到两段区间，分别表示前缀为 $P$ 的串，和后缀为 $Q$ 的串。

想象其在二维空间中，每个串映射成一个二维的位置。

经典的二维数点问题，与其他做法不同，我使用莫队和树状数组维护矩形内点的个数。

对于一维用莫队维护区间状态，另一维用树状数组维护单点修改并求区间和。

主要难在问题转换上，复杂度 $\operatorname{O}(n\times\log n\times\sqrt n)$。

------------

复杂度很高，但不卡常最优解。

欢迎大佬 hack。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=1e5+84;
int n,m,sqn,l=1,r,T[maxn];
pair<string,int> f[maxn];
string z[maxn],pp,qq;
struct Query{
    int xl,xr,yl,yr,id,ans;
    friend bool operator<(Query xy,Query zb){
        if((xy.yl-1)/sqn==(zb.yl-1)/sqn){
            if(((xy.yl-1)/sqn)&1)
                return xy.yr>zb.yr;
            return xy.yr<zb.yr;
        }
        return xy.yl<zb.yl;
    }
}q[maxn];
inline int lowbit(int x){
    return x&(-x);
}
inline void modify(int x,int delta){
    while(x<=n){
        T[x]+=delta;
        x+=lowbit(x);
    }
    return ;
}
inline int query(int x){
    int res=0;
    while(x){
        res+=T[x];
        x-=lowbit(x);
    }
    return res;
}
inline bool cmp(Query xy,Query zb){
    return xy.id<zb.id;
}
int main(){
    scanf("%d%d",&n,&m);
    sqn=(n-1)/sqrt(m)+1;
    for(int i=1;i<=n;i++)
        cin>>z[i];
    sort(z+1,z+n+1);
    for(int i=1;i<=n;i++){
        f[i]={z[i],i};
        reverse(f[i].first.begin(),f[i].first.end());
    }
    sort(f+1,f+n+1);
    for(int i=1;i<=m;i++){
        cin>>pp>>qq;
        reverse(qq.begin(),qq.end());
        q[i].xl=lower_bound(z+1,z+n+1,pp)-z;
        q[i].yl=lower_bound(f+1,f+n+1,make_pair(qq,-168))-f;
        pp[pp.size()-1]++;
        qq[qq.size()-1]++;
        q[i].xr=lower_bound(z+1,z+n+1,pp)-z-1;
        q[i].yr=lower_bound(f+1,f+n+1,make_pair(qq,-168))-f-1;
        q[i].id=i;
    }
    sort(q+1,q+m+1);
    for(int i=1;i<=m;i++){
        while(l>q[i].yl){
            l--;
            modify(f[l].second,1);
        }
        while(l<q[i].yl){
            modify(f[l].second,-1);
            l++;
        }
        while(r<q[i].yr){
            r++;
            modify(f[r].second,1);
        }
        while(r>q[i].yr){
            modify(f[r].second,-1);
            r--;
        }
        q[i].ans=query(q[i].xr)-query(q[i].xl-1);
    }
    sort(q+1,q+m+1,cmp);
    for(int i=1;i<=m;i++)
        printf("%d\n",q[i].ans);
    return 0;
}
```
