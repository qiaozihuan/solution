$n=7500$ 怎么被题解区一篇篇 $\mathcal O(n^2\log n)$ 快刀斩乱麻冲过去了......还是讲一下 $\mathcal O(n^2)$ 的正解吧。

首先考虑如何求解单个字符串。显然，当长度为偶数，且两种字符均出现奇数次时无解，否则必有解。

最优的移动方法是拉出所有字符 `G`，把这些位置两两配对，每次移动可以让两个位置的中点移动 $0.5$ 步，要使中点移到整个串的中点，因此距离为 $|n+1-p_x-p_y|$。如果 `G` 有奇数个，中间那个得恰好移到中点上，距离为 $|\frac{n+1}{2}-p_x|$。

直接暴力可以做到 $\mathcal O(n^3)$。

思考如何优化。我们可以枚举中心，可能是一个 `G`，也可能是两个相邻的 `G`，并依次向两侧扩展，做扫描线。比如现在扩展到了 $p_x$ 和 $p_y$，我们可以顺带计算出 $l\in[p_{x-1}+1,p_x]$，$r\in[p_y,p_{y+1}-1]$ 的所有 $[l,r]$ 的答案。

$(x,y)$ 对 $[l,r]$ 的贡献为 $|l+r-p_x-p_y|$。那么扫描线的过程中，维护所有 $p_x+p_y$ 的各个值的数量和总和，查询的时候拆开绝对值分类即可。用树状数组容易做到 $\mathcal O(n^2\log n)$，因为每个区间只会被枚举一次，所以复杂度正确。

既然都已经均摊了，能不能把树状数组也均摊掉？想了一下发现显然可以，直接维护一个指针表示目前扫到的 $l+r$，那么对于枚举一个 $l$，右端点至多移动 $2(p_{y+1}-p_y)$ 次，$x$ 变化时造成的总移动至多 $2n$ 次，因此总指针移动次数还是 $\mathcal O(n^2)$ 的。而移动一位显然容易 $\mathcal O(1)$ 修改，所以总复杂度为 $\mathcal O(n^2)$。

```cpp
#include<bits/stdc++.h>
typedef long long ll;
typedef long double ld;
typedef unsigned long long ull;
#define pii pair<ll,ll>
#define rep(i,a,b) for(int i=(a);i<=(b);++i)
#define per(i,a,b) for(int i=(a);i>=(b);--i)
using namespace std;
bool Mbe;
ll read(){
    ll x=0,f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
    return x*f;
}
void write(ll x){
    if(x<0)putchar('-'),x=-x;
    if(x>9)write(x/10);
    putchar(x%10+'0');
}
const ll N=7.5e3+9;
int n,a[N],pos[N],cnt,sum[N][2];
ll ans,totsum;
char s[N];
int scnt[N<<1],totcnt;
bool Med;
int main(){
    cerr<<fabs(&Med-&Mbe)/1048576.0<<"MB\n";
    scanf("%s",s+1),n=strlen(s+1);
    rep(i,1,n){
        rep(j,0,1)sum[i][j]=sum[i-1][j];
        if(s[i]=='G')sum[i][0]++,pos[++cnt]=i;
        else sum[i][1]++;
    }
    rep(i,1,n){
        rep(j,i,n){
            int c0=sum[j][0]-sum[i-1][0];
            if((c0&1)&&((j-i)&1))ans--;
        }
    }
    rep(i,1,cnt){
        memset(scnt,0,sizeof(scnt));
        totcnt=totsum=0;
        int u=i,v=i,ptr=-1,curcnt=0;
        ll cursum=0;
        while(u>=1&&v<=cnt){
            if(u!=v){
                int val=pos[u]+pos[v];
                scnt[val]++,totcnt++,totsum+=val;
                if(val<=ptr)curcnt++,cursum+=val;
            }
            int pl=(u==1?1:pos[u-1]+1);
            int pr=(v==cnt?n:pos[v+1]-1);
            rep(p,pl,pos[u]){
                rep(q,pos[v],pr){
                    while(ptr<p+q)ptr++,curcnt+=scnt[ptr],cursum+=scnt[ptr]*ptr;
                    while(ptr>p+q)curcnt-=scnt[ptr],cursum-=scnt[ptr]*ptr,ptr--;
                    if((q-p+1)&1){
                        ans+=abs((p+q)/2-pos[i]);
                        ans+=curcnt*(p+q)-cursum;
                        ans+=(totsum-cursum)-(totcnt-curcnt)*(p+q);
                    }
                }
            }
            u--,v++;
        }
    }
    rep(i,1,cnt-1){
        memset(scnt,0,sizeof(scnt));
        totcnt=totsum=0;
        int u=i,v=i+1,ptr=-1,curcnt=0;
        ll cursum=0;
        while(u>=1&&v<=cnt){
            int val=pos[u]+pos[v];
            scnt[val]++,totcnt++,totsum+=val;
            if(val<=ptr)curcnt++,cursum+=val;
            int pl=(u==1?1:pos[u-1]+1);
            int pr=(v==cnt?n:pos[v+1]-1);
            rep(p,pl,pos[u]){
                rep(q,pos[v],pr){
                    while(ptr<p+q)ptr++,curcnt+=scnt[ptr],cursum+=scnt[ptr]*ptr;
                    while(ptr>p+q)curcnt-=scnt[ptr],cursum-=scnt[ptr]*ptr,ptr--;
                    ans+=curcnt*(p+q)-cursum;
                    ans+=(totsum-cursum)-(totcnt-curcnt)*(p+q);
                }
            }
            u--,v++;
        }
    }
    write(ans);
    cerr<<"\n"<<clock()*1.0/CLOCKS_PER_SEC*1000<<"ms\n";
    return 0;
}
```
