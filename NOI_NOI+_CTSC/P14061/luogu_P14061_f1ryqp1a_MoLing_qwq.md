题意：给定字符串 $S$，$q$ 次询问，每次给定 $l,r,k$，求至多从 $S[l\dots r]$ 中选出多少长度 $\ge k$ 的不交回文子串。$n,q\le 2\times 10^5$，时间限制 $1.5$ 秒。

考虑 $O(n^2)$ 暴力。首先拍一个 [Manacher](https://www.luogu.com.cn/problem/P3805) 求出每个中心的最长回文子串，于是可以 $O(1)$ 判断区间是否回文。

考虑贪心。对于一次询问 $l,r,k$，只会选取长为 $k$ 或 $k+1$ 的回文子串，否则考虑两边缩短一个字符，不劣。于是从左往右遍历，每次选取最靠左的长 $k$ 或 $k+1$ 的回文子串即可。

```cpp
for(int i=1,l,r,k;i<=q;++i){
    l=a[i].l,r=a[i].r,k=a[i].k;
    if(k==1)ans[a[i].id]=r-l+1;
    else{
        int res=0;
        for(int j=l;j<=r-k+1;){
            if(pal(j,j+k-1))++res,j+=k-1;
            else if(j+k<=r&&pal(j,j+k))++res,j+=k;
            ++j;
        }
        ans[a[i].id]=res;
    }
}
```

考虑特殊性质，所有询问的 $k$ 相等。维护 $nxt_i$ 表示 $i$ 及右边下一个长为 $k$ 或 $k+1$ 的回文子串的结束位置 $+1$。问题转化为，初始令 $p=l$，每次令 $p=nxt_p$，问至多跳几次可以保持 $p\le r+1$。倍增即可，时间复杂度 $O(n\log n)$。

考虑一般情况。发现 $O(n^2)$ 暴力速度慢的原因之一，是要通过遍历，寻找下一个合适长度的回文串开始的位置。如果可以解决这个问题，那么单次询问的复杂度就变成了 $O(\dfrac{r-l+1}{k})$。此时，若取一个合适的 $R$，在 $k\le R$ 时倍增预处理，$k>R$ 时暴力，那么总时间复杂度就变成 $O(nR\log n+q\log R+\dfrac{nq}{R})$。取合适的 $R$ 就可以降低复杂度。

尝试解决这个问题。不妨将询问按 $k$ 从小到大排序。只需动态维护哪些中心位置（当然，要分奇偶）有长度为 $k$ 或 $k+1$ 的回文串。由于一个回文串，删去两端字符后仍为回文串，因此随 $k$ 增大，有长度合适的串的中心位置所成集合，只会不断地删除数。将中心位置集合平移一定值（即集合里所有数减少一定值），就是回文串的起始位置集合。

于是，为了寻找下一个合适的起始位置，需要维护一个集合，支持删数，查询后继。可以线段树上二分，但是会导致时间复杂度为 $O(\dfrac{nq\log n}{R})$；好像也可以并查集，做到 $O(\dfrac{nq\alpha(n)}{R})$。然而不如直接 `bitset`，可以 $O(\dfrac{nq}{w}+\dfrac{nq}{R})$，常数极小，显然跑不满。

现在的时间复杂度是 $O(nR\log n+q\log R+\dfrac{nq}{w}+\dfrac{nq}{R})$。取 $R=\sqrt{\dfrac{q}{\log n}}$ 得 $O(n\sqrt{q\log n}+\dfrac{nq}{w})$，发现无法通过。

考虑倍增的 $nR\log n$ 与 $q\log R$ 不平衡，改用 [弹飞绵羊](https://www.luogu.com.cn/problem/P3203) 的分块可以 $O(nR+q\sqrt{n})$。现在取 $R=\sqrt{n}$ 得总复杂度 $O(n\sqrt{q}+q\sqrt{n}+\dfrac{nq}{w})$。上半和下半的常数均较小，可以通过。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 200009
#define B 18
#define L 448
#define R 250
#define ll long long
int n,q,ans[N];char s[N],t[N];
struct ev{int l,r,k,id;}a[N];
inline bool cmp(const ev&a,const ev&b){return a.k<b.k;}
int st[N],ed[N],bel[N],K,nxt[N],jmp[N],cnt[N];
bool pal(int,int);
void init(int k){
    for(int i=1;i<=n+2;++i)nxt[i]=n+2;
    for(int i=1;i<=n;++i){
        if(i+k-1<=n&&pal(i,i+k-1))nxt[i]=i+k;
        else if(i+k<=n&&pal(i,i+k))nxt[i]=i+k+1;
    }
    for(int i=n;i>=1;--i){
        if(nxt[i]==n+2)nxt[i]=nxt[i+1];
    }
    for(int i=n;i>=1;--i){
        if(bel[nxt[i]]>bel[i])jmp[i]=i,cnt[i]=0;
        else jmp[i]=jmp[nxt[i]],cnt[i]=cnt[nxt[i]]+1;
    }
}
int _init_manacher(int n,char *s,char *t){
    for(int i=1;i<=n;++i)t[i<<1]='#',t[i<<1|1]=s[i];
    t[(n+1)<<1]='#',t[1]='~',t[(n+1)<<1|1]='$';
    return (n<<1)+3;
}
void manacher(int n,char *s,int *odd,int *even){
    static char c[N<<1];
    static int len,p,maxr,res[N<<1];
    len=_init_manacher(n,s,c);
    p=maxr=0;
    for(int i=2;i<len;++i){
        res[i]=i>maxr?0:min(res[(p<<1)-i],maxr-i);
        while(c[i-res[i]]==c[i+res[i]])++res[i];
        --res[i];
        if(i+res[i]>maxr)maxr=i+res[i],p=i;
    }
    for(int i=3;i<=(n<<1|1);i+=2)odd[i>>1]=res[i];
    for(int i=4;i<=(n<<1);i+=2)even[(i>>1)-1]=res[i];
}
int odd[N],even[N];
inline bool pal(int l,int r){
    if((l+r)&1)return even[(l+r)>>1]>=r-l+1;
    return odd[(l+r)>>1]>=r-l+1;
}
bitset<N> ao,ae,arr;
#define fi first
#define se second
#define pii pair<int,int>
#define mkp make_pair
vector<int> v[N]; 
int main(){
    scanf("%d%d%s",&n,&q,s+1);
    for(int l=1,r=L;l<=n;l+=L,r+=L){
        ++K;st[K]=l,ed[K]=min(r,n);
        for(int i=st[K];i<=ed[K];++i)bel[i]=K;
    }
    bel[n+1]=bel[n+2]=K+1;
    manacher(n,s,odd,even);
    for(int i=1;i<=n;++i)t[i]=s[n-i+1];
    for(int i=1;i<=q;++i)scanf("%d%d%d",&a[i].l,&a[i].r,&a[i].k),a[i].id=i;
    sort(a+1,a+q+1,cmp);
    int lst=0;
    for(int i=1;i<=n;++i)ao[i]=1;
    for(int i=1;i<n;++i)ae[i]=1;
    for(int i=1;i<=n;++i)v[odd[i]].push_back(i);
    for(int i=1;i<n;++i)v[even[i]].push_back(i);
    for(int i=1,l,r,k,res;i<=q;++i){
        l=a[i].l,r=a[i].r,k=a[i].k;
        for(int t=lst+1;t<=k;++t){
            if(t&1){
                for(int p:v[t-1])ae[p]=0;
            }
            else{
                for(int p:v[t-1])ao[p]=0;
            }
        }
        lst=k;
        if(k==1){ans[a[i].id]=r-l+1;continue;}
        if((k!=a[i-1].k||i==1)&&k<=R)init(k);
        if(k<=R){
            int res=0;
            while(bel[l]<bel[r]){
                res+=cnt[l],l=jmp[l];
                if(nxt[l]<=r+1)++res,l=nxt[l];
                else break;
            }
            while(nxt[l]<=r+1)++res,l=nxt[l];
            ans[a[i].id]=res;
            continue;
        }
        if(i==1||a[i-1].k!=k)arr=(ao>>(k>>1))|(ae>>((k-1)>>1));
        res=0;
        for(int j=l;j<=r;){
            j=arr._Find_next(j-1);
            if(j>r)break;
            if(j+k-1<=r&&pal(j,j+k-1))++res,j+=k;
            else if(j+k<=r&&pal(j,j+k))++res,j+=k+1;
            else break;
        }
        ans[a[i].id]=res;
    }
    for(int i=1;i<=q;++i)printf("%d\n",ans[i]);
    return 0;
}
```

> Heads up the wheels are singing  
> The whispers and secrets they'd keep  
> To hope We bound  
> Break free we chased our dreams beneath the   starry night  
> In the face of god we rose as one
