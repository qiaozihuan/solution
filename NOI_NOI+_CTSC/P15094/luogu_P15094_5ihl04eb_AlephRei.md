## 题意

给定长度为 $n$ 的序列 $\{a\}$。还有一个无限长的二进制序列 $\{w\}$，初始全为 $1$。$q$ 次操作，可以将 $w$ 的一位取反；可以求区间 $[l,r]$ 内多少**种**$a_i$ 满足 $w_{a_i}=1$；可以对 $a$ 单点修改。

## 题解

先考虑朴素的静态区间颜色（即种类）数，**令 $b_i$ 为 $a_i$ 上次出现的下标**，则 $a_i$ 是区间 $[l,r]$ 的**第一次出现颜色 $a_i$** 等价于 $b_i<l$。这个问题扩展到动态、强制在线都可以 $\text{polylog }$，但是套上本题这样阴间的条件，确实不太能了。于是考虑根号算法。

但是前面那套思路不能丢。比如我们先预备一下如何根号求动态强制在线区间颜色数。每次 $a_i$ 的改动会改掉 $O(1)$ 个点的 $b_i$。对于 $b_i<l$ 的问题，我们先对下标 $b_i$ 分块，每个块又进行值域分块，弄一个 $O(\sqrt n)$ 单点修改，$O(1)$ 区间查询。具体地是维护整块整块之间维护前缀和，散块内部也维护前缀和。

但是修改 $w_i$ 可能一下动一大片 $a_i$，肯定是没戏了。我们选择祭出**时间分块**。这里时间分块不是单纯地重构，因为上述内容重构很耗时。时间分块（也就是把操作序列分块）以 $B$ 为块长。答案可以拆成两部分：一部分是块内修改没有波及到的颜色，另一部分是被波及的。未波及的是完全离线的，但是要求做 $\frac{q}{B}$ 次，按照 $b_i$ 和 $l$ 扫描线，$l$ 单增时越来越多 $b_i$ 加进去了，加进去的位置就是 $1$，然后需要求 $[l,r]$ 区间和，可以考虑 $O(1)$ 单点修改，$O(\sqrt n)$ 区间查询的，这就是朴素的分块。单点修改有 $\frac{nq}{B}$ 次，区间查询只有 $q$ 次所以复杂度是对的。

现在考虑被波及的颜色，顶多有 $O(B)$ 个，直接枚举这个颜色，于是不用管 $w$ 的问题，只要判定区间 $[l,r]$ 内有无颜色 $i$，注意到这和前面的时间分块毫无关联，直接每个颜色做 $O(\sqrt n)$ 修改，$O(1)$ 查询区间和的分块即可。这样子可能需要 unordered\_map 维护，或者精细实现。

视作 $n,q$ 同阶时复杂度为 $O(n\sqrt n)$，但常数太大了，而且不好写。

诶发现好像 $b_i$ 都完全用不上了。具体地把询问挂到 $l$ 上，**倒序**扫一遍序列，维护每个颜色上次出现位置 $pos$，只要 $pos\le r$ 即可贡献，这个用 $O(1)$ 修改，$O(\sqrt n)$ 查询区间和做。

被波及的颜色要改良原来分块的常数，就是和**查询平衡复杂度**（应该说是平衡“常数”），查询的时候可以访问散块，再枚举颜色，要是散块没有的，只能在整块中，整块只有根号个，于是可以存得下。

所以这就是一个**不断颠覆之前的想法的过程**。

于是写出了[初始版代码](https://www.luogu.com.cn/record/278435433)，但是过不去，于是不粘了。

卡常一段时间后，得到以下代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
//#define int ll
#define ul unsigned
#define ull unsigned ll
#define db double
#define ldb long db
#define mp make_pair
#define fi first
#define se second
#define pii pair<int,int>
#define pbI push_back
#define inf 1000000000
#define mdI int mid=(l+r)>>1
#define lowbit(x) ((x)&(-x))
#define ppc(x) __builtin_popcount(x)
#define rep(a,b,c) for(signed a=b;a<=c;a++)
#define vep(a,b,c) for(signed a=b;a>=c;a--)
#define gint __int128//CF用不了
#define MOD 998244353//1000000007
#define MAXN 300010
#define gc() getchar()//getchar_unlocked()
int qread(){
    char o=gc();int f=1,x=0;
    for(;!isdigit(o);o=gc())if(o=='-')f=-1;
    for(;isdigit(o);o=gc())x=x*10+o-'0';
    return f*x;
}
void chmi(int &x,int y){x=min(x,y);}
void chmx(int &x,int y){x=max(x,y);}
void chmd(int &x,ll y){x=x+y;if(x>=MOD)x-=MOD;}
//void chmd(ll&x,ll y){x=x+y;if(x>=MOD)x-=MOD;}
ll qp(gint a,ll b,ll p=MOD){gint rs=1;while(b){if(b&1)rs=rs*a%p;a=a*a%p;b>>=1;}return rs;}
int FL;
void zini(){FL=clock();}
void zeit(){cerr<<(clock()-FL)*1.0/CLOCKS_PER_SEC<<endl;}
bool FLA;
int n,q,a[MAXN];
int Bt,B,bel[MAXN],L[MAXN],R[MAXN],S;
int qt[MAXN],qa[MAXN],qb[MAXN];
int c[MAXN<<1],len;
bool vis[MAXN<<1],w[MAXN<<1],can[MAXN<<2];
int uni[MAXN],cnt;
int fd(int x){
    int v=lower_bound(c+1,c+1+len,x)-c;
    return c[v]==x?v:0;
}
int Q[MAXN];
int lztg[MAXN],_va[MAXN];
void add(int x,int v){lztg[bel[x]]+=v;_va[x]+=v;}
int que(int x){
    int p=bel[x],ans=0;
    rep(i,L[p],x)ans+=_va[i];
    rep(i,1,bel[x]-1)ans+=lztg[i];
    return ans;
}
void cls(){memset(lztg,0,sizeof(lztg));memset(_va,0,sizeof(_va));}
int lst[MAXN<<1];
int va[MAXN<<1][200];
int ans[MAXN];
bool cmp(int x,int y){return qa[x]<qa[y];}
bool FLB;
signed main(){
    cerr<<((&FLA)-(&FLB))/1024.0/1024<<endl;
    //freopen("a.in","r",stdin);
    cin>>n>>q;Bt=600;B=1600;
    rep(i,1,n)c[++len]=a[i]=qread();
    rep(i,1,n){bel[i]=(i-1)/B+1;if(!L[bel[i]])L[bel[i]]=i;R[bel[i]]=i;}S=bel[n];
    rep(i,1,q){
        qt[i]=qread(),qa[i]=qread();if(qt[i]!=1)qb[i]=qread();
        if(qt[i]==3)c[++len]=qb[i];
    }
    sort(c+1,c+1+len);len=unique(c+1,c+1+len)-c-1;
    rep(i,1,n)a[i]=fd(a[i]);
    rep(i,1,q){if(qt[i]==1)qa[i]=fd(qa[i]);if(qt[i]==3)qb[i]=fd(qb[i]);}
    rep(i,1,n){rep(j,bel[i],S)va[a[i]][j]++;}
    for(int l=1,r;l<=q;l=r+1){
        int _cnt=0;r=l;
        while(r<q&&_cnt<=Bt)_cnt+=(qt[r++]!=2);
        _cnt=0;
        rep(i,l,r){
            if(qt[i]==1)vis[qa[i]]=1;
            if(qt[i]==2){Q[++_cnt]=i;}
            if(qt[i]==3)vis[qb[i]]=vis[a[qa[i]]]=1;
        }
        sort(Q+1,Q+1+_cnt,cmp);
        cls();
        vep(i,n,1){
            if(!w[a[i]]&&!vis[a[i]]){
                if(lst[a[i]])add(lst[a[i]],-1);
                lst[a[i]]=i;
                add(i,1);
            }
            while(_cnt&&qa[Q[_cnt]]==i){ans[Q[_cnt]]+=que(qb[Q[_cnt]]);_cnt--;}
        }
        cnt=0;
        rep(i,1,len)if(vis[i])uni[++cnt]=i;
        rep(i,l,r){
            if(qt[i]==1){w[qa[i]]^=1;}
            else if(qt[i]==3){
                int p=qa[i],P=bel[p];
                rep(j,P,S)va[a[p]][j]--,va[qb[i]][j]++;
                a[p]=qb[i];
            }
            else{
                int pl=bel[qa[i]],pr=bel[qb[i]];
                if(pl==pr){
                    rep(j,qa[i],qb[i])if(vis[a[j]]&&!w[a[j]]&&!can[a[j]])can[a[j]]=1,ans[i]++;
                    rep(i,1,cnt)can[uni[i]]=0;
                    continue;
                }
                rep(j,qa[i],R[pl])if(vis[a[j]]&&!w[a[j]]&&!can[a[j]])can[a[j]]=1,ans[i]++;
                rep(j,L[pr],qb[i])if(vis[a[j]]&&!w[a[j]]&&!can[a[j]])can[a[j]]=1,ans[i]++;
                rep(j,1,cnt){
                    if(!w[uni[j]]&&!can[uni[j]]){
                        ans[i]+=(va[uni[j]][pr-1]-va[uni[j]][pl])>0;
                    }
                }
                rep(i,1,cnt)can[uni[i]]=0;
            }
        }
        rep(i,0,len)vis[i]=lst[i]=0;
    }
    rep(i,1,q)if(qt[i]==2)printf("%d\n",ans[i]);
}
//有用的优化：把vector存储Q改成数组排序
```

卡常的思路有很多，譬如调块长；在询问 $[l,r]$ 长度较短时暴力。竟然最终都不如块内用 vector 存储询问换成将询问排序。
