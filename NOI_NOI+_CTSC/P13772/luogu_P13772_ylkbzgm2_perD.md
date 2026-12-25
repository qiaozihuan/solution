### Solution

这个问题很难直接用哈希去做。考虑分治，每次处理跨越中点的答案，其余情况被划分为子问题。

![](https://cdn.luogu.com.cn/upload/image_hosting/nl2g13mf.png)

存在两种情况，截前半段或后半段。

![](https://cdn.luogu.com.cn/upload/image_hosting/gplfhl30.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/w2n3nx6q.png)

考虑将其变为前缀和后缀的问题，从中点截开，把 $[l,mid]$ 拼在 $[mid+1,r]$ 后面。这样就可以预处理出来 $s_{l,r}$ 及其翻转串的 Z 函数，快速匹配某个长度对应的串。注意到判断其合法的条件就是让这两对 a 和 b 对应匹配，以及几个边界条件，时间复杂度 $\mathcal{O}(qn \log n)$。


### Code

```cpp
/* ChongYun */
#include<bits/stdc++.h>
#define File(s,t) freopen(s".in","r",stdin),freopen(t".out","w",stdout)
#define Time() cerr<<fixed<<setprecision(6)<<1.*(double)(clock()-__st)/CLOCKS_PER_SEC<<"s\n"
#define Memory() cerr<<fixed<<setprecision(6)<<1.*fabs(&__t-&__s)/1024./1024.<<"MB\n"
char __s; clock_t __st;
#define int long long
#define ldb long double
#define ull unsigned long long
#define reg register

using namespace std;

#define pii pair<int,int>
#define fir first
#define sec second


#define flush() fwrite(obuf,1,O-obuf,stdout)
#define putchar(x) ((O==obuf+(1<<21))&&(flush(),O=obuf)),*O++=x
char buf[1<<23],*p1=buf,*p2=buf,obuf[1<<23],*O=obuf;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
#define chLimit(x) (x>='a'&&x<='z')
inline char gc(){ reg char ch=getchar();while(!chLimit(ch)) ch=getchar();return ch; }

inline int read(){
	reg int x=0,f=1;
	reg char ch=getchar();
	while(ch<'0'||ch>'9'){ if(ch=='-') f=-1;ch=getchar(); }
	while(ch>='0'&&ch<='9') x=x*10+(ch^48),ch=getchar();
	return x*f;
}
inline void write(int x){
	if(x<0) x=-x,putchar('-');
	if(x>9) write(x/10);
	putchar((x%10)^48);
}
inline void write(int x,char ch){ write(x),putchar(ch); }
inline void write(string s){  for(reg int i=0;i<(int)s.size();++i) putchar(s[i]); }
struct Flush{ ~Flush(){ flush(); } }_;
const int N=1e6+5;
int n,q,ans,pos,z[N],p[N];
char S[N];
string s,t;
void upd(int x,int k,int lim){
    if(k<lim) return ;
    if(ans<x) ans=x,pos=k;
    else if(ans==x) pos=min(pos,k);
}
void solve(int l,int r){
    if(l==r) return ;
    int mid=(l+r)>>1,len=r-l+1;
    s=" ",t=" ";
    for(int i=mid+1;i<=r;++i) s+=S[i];
    for(int i=l;i<=mid;++i) s+=S[i];
    z[1]=p[1]=len;
    for(int i=2,r=0,j=0;i<=len;++i){
        z[i]=(i<=r?min(z[i-j+1],r-i+1):0);
        while(i+z[i]<=len&&s[i+z[i]]==s[z[i]+1]) ++z[i];
        if(i+z[i]-1>r) r=i+z[i]-1,j=i;
    }
    for(int i=mid;i>=l;--i) t+=S[i];
    for(int i=r;i>=mid+1;--i) t+=S[i];
    for(int i=2,r=0,j=0;i<=len;++i){
        p[i]=(i<=r?min(p[i-j+1],r-i+1):0);
        while(i+p[i]<=len&&t[i+p[i]]==t[p[i]+1]) ++p[i];
        if(i+p[i]-1>r) r=i+p[i]-1,j=i;
    }
    reverse(p+1,p+len+1);
    int L=mid-l+1,R=r-mid;
    for(int i=1,u,v;i<=min(L,R);++i){
        u=min({z[i+1],R-i}),v=p[i];
        if(u+v>=i) upd(i,mid-v+1,l);
        u=z[len-i+1],v=min({p[len-i],L-i});
        if(u+v>=i) upd(i,mid-i-v+1,l);
    }
    solve(l,mid),solve(mid+1,r);
}
namespace Tracy{
    void Main(){
        n=read(),q=read();
        for(int i=1;i<=n;++i) S[i]=gc();
        while(q--){
            int l=read(),r=read();
            ans=0,pos=l,solve(l,r);
            write(ans,' '),write(pos,'\n');
        }
    }
	char __t;
    int Reznik(int T=1){
        __st=clock();
	    while(T--) Main();
	    return /*Time(),Memory(),*/0;
    }
}

signed main(){ 
	// File("","");
	return Tracy::Reznik(); 
}

```
