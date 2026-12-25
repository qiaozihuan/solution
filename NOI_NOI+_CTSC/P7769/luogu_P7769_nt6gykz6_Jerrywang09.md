很不套路的字符串题。

如何转化题目中的限制条件？抽出相邻两项，
$$
a_i+a_{i+k}=s\\
a_{i+1}+a_{i+k+1}=s\\
$$

两式做差得：
$$
a_{i+1}-a_i=-(a_{i+k+1}-a_{i+k})
$$
另外还需要满足的条件：
$$
a_{i+k}=s-a_{i}
$$

因此，只需要把差分数组 $d$ 及其相反数 $d'=-d$ 看成字符串拼在一起，求其后缀数组。对于每个询问 $(s,l,r)$，找到开头为 $s-a_l$ 且与后缀 $d_l$ 公共前缀最长的后缀 $d'_{ans}$。只需要找后缀数组上前后离得最近的即可。

```cpp
// P7769 「CGOI-1」大师选徒
#include <cstdio>
#include <iostream>
#include <vector>
#define ll long long
#define rep(i, s, t) for(int i=s; i<=t; ++i)
#define debug(x) cerr<<#x<<":"<<x<<endl;
const int N=1600010; int B=400010;
using namespace std;

int n, m, T, a[N], b[N];
int sa[N], rnk[N], cnt[N], tmp[N], last[N], ht[N], mn[20][N], lg[N];
void init()
{
    rep(i, 1, n) sa[i]=i, rnk[i]=a[i], sa[n+i]=rnk[n+i]=0;
    int mx=B;
    for(int len=2; len/2<=n; len<<=1)
    {
        rep(i, 0, mx) cnt[i]=0;
        rep(i, 1, n) cnt[rnk[i+len/2]]++;
        rep(i, 1, mx) cnt[i]+=cnt[i-1];
        rep(i, 1, n) tmp[cnt[rnk[i+len/2]]--]=i;
        rep(i, 0, mx) cnt[i]=0;
        rep(i, 1, n) cnt[rnk[i]]++;
        rep(i, 1, mx) cnt[i]+=cnt[i-1];
        for(int i=n; i; i--)
        {
            int x=tmp[i]; sa[cnt[rnk[x]]--]=x;
        }
        rep(i, 1, n) last[i]=rnk[i];
        mx=1, rnk[sa[1]]=1;
        rep(i, 2, n)
        {
            if(!(last[sa[i-1]]==last[sa[i]] && last[sa[i-1]+len/2]==last[sa[i]+len/2]))
                mx++;
            rnk[sa[i]]=mx;
        }
        if(mx==n) break;
    }
    int h=0;
    rep(i, 1, n) if(rnk[i]!=1)
    {
        if(h) h--;
        int j=sa[rnk[i]-1];
        while(i+h<=n && j+h<=n && a[i+h]==a[j+h]) h++;
        ht[rnk[i]]=h;
    }
    rep(i, 2, n) mn[0][i]=ht[i];
    rep(j, 1, lg[n]) rep(i, 2, n-(1<<j)+1)
        mn[j][i]=min(mn[j-1][i], mn[j-1][i+(1<<j-1)]);
}
inline int lcp(int l, int r)
{
    if(!l || !r) return 0;
    l++; int k=lg[r-l+1];
    return min(mn[k][l], mn[k][r-(1<<k)+1]);
}
int pre[N], val[N]; bool ans[N];
struct Query {int x, len, id;};
vector<Query> q[N];

int main()
{
#ifdef Jerrywang
    freopen("E:/OI/in.txt", "r", stdin);
#endif
    rep(i, 2, N-1) lg[i]=lg[i>>1]+1;
    scanf("%d%d", &m, &T);
    rep(i, 1, m) scanf("%d", b+i);
    rep(i, 2, m) a[++n]=b[i]-b[i-1];
    a[++n]=B;
    rep(i, 2, m) a[++n]=b[i-1]-b[i], val[n]=b[i-1];
    rep(i, 1, n) a[i]+=n;
    B+=n; init();
    rep(i, 1, T)
    {
        int s, l, r; scanf("%d%d%d", &s, &l, &r);
        q[rnk[l]].push_back({s-b[l], r-l, i});
    }
    rep(i, 1, n)
    {
        for(auto [x,len,id]:q[i])
        {
            if(pre[x] && lcp(pre[x], i)>=len) ans[id]=1;
        }
        int x=val[sa[i]];
        if(x) pre[x]=i;
    }
    rep(i, 1, n) pre[i]=0;
    for(int i=n; i; i--)
    {
        for(auto [x,len,id]:q[i])
        {
            if(pre[x] && lcp(i, pre[x])>=len) ans[id]=1;
        }
        int x=val[sa[i]];
        if(x) pre[x]=i;
    }
    rep(i, 1, T) puts(ans[i]?"Yes":"No");

    return 0;
}
```
