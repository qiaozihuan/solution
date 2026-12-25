### Solution

下文中 $s$ 表示原串，$s'$ 表示原串的翻转串。

子串显然是后缀的一段前缀。这个过程显然可以先求看作 $s$ 与 $s$ 后缀的匹配长度，考虑先跑出 $s$ 自身的 Z 函数 $z$。如果是查找翻转串，考虑也跑出 $s$ 前缀对 $s'$ 的 Z 函数 $p$ 再翻转之后的 $p'$。

大概解释一下的话就是：$z_i$ 表示以 $i$ 为左端点向右拓展匹配 $s$ 前缀的最长长度，$p'_i$ 表示以 $i$ 为右端点向左拓展匹配 $s$ 前缀的翻转串的最长长度。

考虑一个长度 $l$。问题在于如何覆盖。覆盖的过程其实找下一个跳到的位置，那么跳跃中的一些区间显然是没必要走的。

具体地，如果存在三段区间有交，那么中间的那段可以跳过。你发现每次跳跃距离的小或大会导致下一次能跳到的位置变少或变多，这样剩下的区间个数顶多是 $\mathcal{O}(\frac{n}{l})$ 级别的。故跳跃次数是调和级数的，均摊下来总复杂度为 $\mathcal{O}(n \log n)$。

所以我们现在可以暴力跳了。嘻嘻。

从小到大枚举长度 $i$。观察 $p'$ 与 $z$ 的定义，定义一个 $q$ 表示以 $i$ 为左端点向右拓展匹配 $s$ 前缀的翻转串的最长长度，那么显然 $p'$ 是 $q$ 向右平移 $i-1$ 位的结果。检查某个长度 $x$ 的前缀是否在某个后缀 $i$ 中出现的依据就是 $z_i\ge x,q_i\ge x$。现在问题转化为了：静态求区间最后一个 $\ge x$ 的位置。

使用线段树上二分显然可以做到 $\mathcal{O}(n \log^2 n)$，但不足以通过。

考虑一个小 trick。定义 $lst_i$ 表示 $[1,i]$ 中最后一个 $\ge x$ 的位置。那么变量仅仅是我们枚举的 $x$，考虑每次是怎样变化的：之前的变化可以继承，新改变的只有为 $x-1$ 的位置。具体地，对于每个以 $h$ 开始的全为 $x-1$ 的段，$lst$ 先全部指向 $h-1$，如果它 $<x-1$ 就继续往前指。

故使用并查集每次从前到后把需要改变的位置 $i$ 并到 $i-1$ 上去。如果写按秩合并就可以做到 $\mathcal{O}(n\log n \alpha(n))$ 的复杂度。

### Code

实现未使用按秩合并。目前是最优解。

```cpp
/* ChongYun */
#include<bits/stdc++.h>
#define File(s,t) freopen(s".in","r",stdin),freopen(t".out","w",stdout)
#define Time() cerr<<fixed<<setprecision(6)<<1.*(double)(clock()-__st)/CLOCKS_PER_SEC<<"s\n"
#define Memory() cerr<<fixed<<setprecision(6)<<1.*fabs(&__t-&__s)/1024./1024.<<"MB\n"
char __s; clock_t __st;
#define ll long long
using namespace std;
#define flush() fwrite(obuf,1,O-obuf,stdout)
#define putchar(x) ((O==obuf+(1<<21))&&(flush(),O=obuf)),*O++=x
char buf[1<<23],*p1=buf,*p2=buf,obuf[1<<23],*O=obuf;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
inline void write(int x){
	if(x<0) x=-x,putchar('-');
	if(x>9) write(x/10);
	putchar((x%10)^48);
}
inline void write(int x,char ch){ write(x),putchar(ch); }
struct Flush{ ~Flush(){ flush(); } }_;
const int N=1e6+5;
int n,z[N],p[N];
char s[N],t[N];
vector<int> S[N],T[N];
int fa[N],Fa[N];
int find(int x){ return fa[x]==x?x:fa[x]=find(fa[x]); }
int Find(int x){ return Fa[x]==x?x:Fa[x]=Find(Fa[x]); }
namespace Tracy{
    void solve(){
        scanf("%s",s+1);
        z[1]=n=strlen(s+1);
        for(int i=2,r=0,j=0;i<=n;i++){
            z[i]=(i<=r?min(z[i-j+1],r-i+1):0);
            while(i+z[i]<=n&&s[i+z[i]]==s[z[i]+1]) ++z[i];
            if(i+z[i]-1>r) r=i+z[i]-1,j=i;
        }
        for(int i=1;i<=n;++i) t[i]=s[n-i+1];
        for(int i=1,r=0,j=0;i<=n;i++){
            p[i]=(i<=r?min(z[i-j+1],r-i+1):0);
            while(i+p[i]<=n&&t[i+p[i]]==s[p[i]+1]) ++p[i];
            if(i+p[i]-1>r) r=i+p[i]-1,j=i;
        }
        for(int i=1;i<=n;++i) S[z[i]].push_back(i);
        for(int i=1;i<=n;++i) T[p[n-i+1]].push_back(i);
        for(int i=1;i<=n;++i) fa[i]=Fa[i]=i;
        for(int i=1;i<n;++i){
            for(int j:S[i-1]) fa[j]=find(j-1);
            for(int j:T[i-1]) Fa[j]=Find(j-1);
            int pos=1,idx,flg=0;
            while(pos+i<=n){
                idx=max(find(min(pos+i,n)),Find(min(pos+2*i-1,n))-i+1);
                if(idx<=pos){ flg=1; break; }
                pos=idx;
            }
            if(!flg) write(i,' ');
        }
        write(n);
    }
	char __t;
    int Reznik(int T=1){
        __st=clock();
	    while(T--) solve();
	    return /*Time(),Memory(),*/0;
    }
}

signed main(){ 
	// File("P12923","P12923");
	return Tracy::Reznik(); 
}
```
