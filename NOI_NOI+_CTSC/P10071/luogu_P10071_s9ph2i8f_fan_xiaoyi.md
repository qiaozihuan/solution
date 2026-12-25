# P10071 [CCO 2023] Triangle Collection
## 思路
看到部分分分布，先考虑不带修应该怎么做。    
首先若能组合出一对腰，就先组成一对腰，后面若腰不够，可以把一些腰拆成两个底用来匹配。  
对于长度为 $l$ 的一对腰，可匹配底的长度范围在 $[1,2\times l-1)$。  
注意到越长的腰，可匹配的底范围严格越大，所以越长的底，可匹配的腰范围严格越小。  
很自然的想到使每对腰优先匹配更长的底。  
若底全部用完，那么剩下的 $x$ 对腰能组合出的三角形个数一定为 $\lfloor\frac{2\times x}{3}\rfloor$。  
组合方法也很简单，只要拆开尽量短的腰，让拆出来的底与剩余腰组合，把剩余腰用完即可。  
找到这个性质后，问题就转化为尽量匹配底。  
对于所有腰对和底，它们都有一个可匹配对方的范围。  
腰可以匹配的底值域是 $[1,2\times l)$，底可以匹配的腰值域是 $[\lceil\frac{l}{2}\rceil,n]$，容易发现一个是某值到最短，一个是某值到最长，在数轴上画出来就是一个可以匹配所有左边的，一个可以匹配所有右边的。  
那这个不就是括号序列匹配吗，我们让底去匹配腰，若有长度为 $l$ 的底直接在 $l$ 加左括号，若有长度为 $l$ 的一对腰直接在 $2\times l-1$ 加右括号。  
然后进行匹配，忽略匹配完后的括号，剩余的所有右括号再按上面的方法匹配即可。  

到这里静态问题就做完了，但是 $O(NQ)$ 的复杂度显然不可过，考虑优化单次查询。  
很经典的方法是套线段树，合并就是左儿子的左括号和右儿子的右括号最大匹配，由于是单点修改，不需要设置懒标记。  
修改的时候算出原先以及现在的腰对数和底个数作差，分别修改左右括号个数。  
查询时答案就是最大节点的匹配数加上剩余右括号全部匹配数。    
有一些注意点：
+ 当前单点位置，自身的左右括号可以匹配。
+ 由于值域是两倍，线段树要开到 $8$ 倍空间。

## 代码
```cpp
#include<bits/stdc++.h>
#define fir first
#define sec second
#define int long long
#define pii pair<int,int>
#define double long double
#define tomin(a,b) a=min(a,b)
#define tomax(a,b) a=max(a,b)
#define fep(i,s,e) for(int i=s;i<e;i++)
#define pef(i,s,e) for(int i=s;i>e;i--)
#define rep(i,s,e) for(int i=s;i<=e;i++)
#define per(i,s,e) for(int i=s;i>=e;i--)
namespace FastIO{
	template<typename T>inline void read(T &x){
		x=0;int f=1;char c=getchar();
		for(;!isdigit(c);c=getchar())if(c=='-')f=-1;
		for(;isdigit(c);c=getchar())x=(x<<1)+(x<<3)+(c^48);x*=f;
	}
	inline void read(char &c){
        c=getchar();
        while(isspace(c))c=getchar();
    }
    inline void read(std::string &s){
        s.clear();char c=getchar();
		for(;isspace(c);c=getchar());
		for(;!isspace(c)&&c!=EOF;c=getchar())s+=c;
    }
	template<typename T,typename...Args>
    void read(T &x,Args&...args){
        read(x);read(args...);
    }
	template<typename T>void print(T x){
		if(x<0)x=-x,putchar('-');
		if(x>9)print(x/10);
		putchar((x%10)^48);
	}
	inline void print(char c){
		putchar(c);
	}
	inline void print(std::string s){
		fep(i,0,s.size())putchar(s[i]);
	}
	inline void print(const char*s){
    	while(*s)putchar(*s++);
	}
	template<typename T,typename...Args>
    void print(const T &x,const Args&...args){
        print(x);print(args...);
    }
}
using namespace std;
using namespace FastIO;
const int N=2e5+47;
struct segment_tree{
	int lcnt[N*8],rcnt[N*8],cnt[N*8];
	void push_up(int p){
		int lc=p*2,rc=p*2+1;
		int cntlr=min(lcnt[lc],rcnt[rc]);
		cnt[p]=cnt[lc]+cnt[rc]+cntlr;
		lcnt[p]=lcnt[lc]+lcnt[rc]-cntlr;
		rcnt[p]=rcnt[lc]+rcnt[rc]-cntlr;
	}
	void update(int p){
		int cntlr=min(lcnt[p],rcnt[p]);
		cnt[p]+=cntlr;
		lcnt[p]-=cntlr;
		rcnt[p]-=cntlr;
	}
	void updatel(int x,int k,int s,int t,int p){
		if(s==x&&x==t){
			lcnt[p]+=k;
			update(p);
			return;
		}
		int mid=(s+t)/2;
		if(x<=mid)updatel(x,k,s,mid,p*2);
		else updatel(x,k,mid+1,t,p*2+1);
		push_up(p);
	}
	void updater(int x,int k,int s,int t,int p){
		if(s==x&&x==t){
			rcnt[p]+=k;
			update(p);
			return;
		}
		int mid=(s+t)/2;
		if(x<=mid)updater(x,k,s,mid,p*2);
		else updater(x,k,mid+1,t,p*2+1);
		push_up(p);
	}
}G;
int n,q,a[N];
signed main(){
	read(n,q);
	int tot=0;
	rep(i,1,n){
		read(a[i]);tot+=a[i];
		G.updatel(i,a[i]%2,1,2*n-1,1);
		G.updater(i*2-1,a[i]/2,1,2*n-1,1);
	}
	while(q--){
		int l,d;read(l,d);
		int olds=a[l]%2,oldd=a[l]/2;
		a[l]+=d;tot+=d;
		int curs=a[l]%2,curd=a[l]/2;
		int dels=curs-olds,deld=curd-oldd;
		G.updatel(l,dels,1,2*n-1,1);
		G.updater(l*2-1,deld,1,2*n-1,1);
		print(G.cnt[1]+G.rcnt[1]*2/3,'\n');
	}
}
```
