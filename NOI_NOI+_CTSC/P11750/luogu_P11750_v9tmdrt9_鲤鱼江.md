## 前言（可以不看）

赛时写正解常数太大被卡了，悲伤，不过复杂度应该是对的。

最开始被特殊性质误导去想了对原序列颜色出现次数阈值分治，但是发现只保留出现次数小于等于根号时的做法也是对的。不过被卡常之后缝上阈值分治能多五分。

## 解法

考虑逐颜色处理询问，对 $m$ 个区间进行序列分块，然后想一想怎么处理整块和散块。

对于散块，考虑对于每个元素暴力询问一遍其所对应的区间中元素出现次数，散块总长度为 $O(q\sqrt m)$，若每次 $O(\log n)$ 查询，复杂度不可接受，故考虑 $O(1)$ 进行回答。

又发现颜色出现次数总和为 $n$（一共只有 $n$ 个数），考虑使用 $O(\sqrt n)$ 单点修改，$O(1)$ 区间求和的分块来平衡一下。具体地，存一下块的前缀和和块内前缀和与后缀和。实现如下：

```cpp
struct Block{//单点加，区间查。 
	int pos[N],lenth,tot,pre[N],lpos[N],rpos[N],Pre[N],Suf[N],n;
	//Pre,Suf:块内前后缀和，pre：块的前缀和。 
	inline void init(const int len){
		lenth=sqrt(len)*1.4;n=len;
		for(int i=1;i<=len;++i) pos[i]=(i-1)/lenth+1;
		for(int i=1;i<=pos[n];++i) lpos[i]=(i-1)*lenth+1,rpos[i]=i*lenth;
		rpos[pos[n]]=n;
	}
	inline void Add(int p,int v){
		int bel=pos[p];
		for(int i=p;i<=rpos[bel];++i) Pre[i]+=v;
		for(int i=lpos[bel];i<=p;++i) Suf[i]+=v;
		for(int i=bel;i<=pos[n];++i) pre[i]+=v;
	}
	inline int Ask(int l,int r){
		int st=pos[l],ed=pos[r];
		if(st==ed) return Pre[r]-(l==lpos[st]?0:Pre[l-1]);
		else return Suf[l]+Pre[r]+pre[ed-1]-pre[st];
	}
}b;
```

然后散块就处理完毕了。

考虑处理整块，对于每个块内求出 $pre_j$ 表示块内左端点小于等于 $j$ 的区间的右端点最大值，然后我们把对应颜色的位置拿出来双指针，因为我们有借助 $pre$ 实现 $O(1)$ 判定一个区间是否被一个块内的某个区间包含的能力，所有我们枚举最终颜色的左端点，则右端点随之单调。发现空间复杂度达到了惊人的 $O(n\sqrt n)$，于是逐块处理。

分析一下复杂度，发现对于出现次数为 $x$ 的数，处理其的复杂度为 $O(x\sqrt n)$，故总时间 $O(n\sqrt n)$。

实际非常好写，以下是没阈值分治的 $50$ 分代码。

```cpp
#include<bits/stdc++.h>
#define mk make_pair
#define sec second
#define endl '\n'
#define fi first

using namespace std;
typedef pair<int,int> pii;

namespace Fread {
	const int SIZE=1<<21;char buf[SIZE],*S,*T;
	inline char getchar() {if(S==T){T=(S=buf)+fread(buf,1,SIZE,stdin);if(S==T)return '\n';}return *S++;}
}
namespace Fwrite {
	const int SIZE=1<<21;
	char buf[SIZE],*S=buf,*T=buf+SIZE;
	inline void flush(){fwrite(buf,1,S-buf,stdout);S=buf;}
	inline void putchar(char c){*S++=c;if(S==T)flush();}
	struct POPOSSIBLE{~POPOSSIBLE(){flush();}}ztr;
}
#define getchar Fread :: getchar
#define putchar Fwrite :: putchar
namespace Fastio{
	struct Reader{
	    template<typename T>
    	Reader& operator >> (T& x) {
        	char c=getchar();T f=1;
        	while(c<'0'||c>'9'){if(c=='-')f=-1;c=getchar();}x=0;
        	while(c>='0'&&c<='9'){x=x*10+(c-'0');c=getchar();}x*=f;
	        return *this;
    	}
	    Reader(){}
	}cin;
	struct Writer{
	    template<typename T>
	    Writer& operator << (T x) {
	        if(x==0){putchar('0');return *this;}
	        if(x<0){putchar('-');x=-x;}
	        static int sta[45];int top=0;
	        while(x){sta[++top]=x%10;x/=10;}
	        while(top){putchar(sta[top]+'0');--top;}
	        return *this;
    	}
    	Writer& operator << (char c) {putchar(c);return *this;}
    	Writer(){}
	}cout;
}
#define cin Fastio :: cin
#define cout Fastio :: cout

const int N=2e5+10;
struct Query{int l,r,id;};
int a[N],ans[N],n,m,q,sum[N],ct[N],val[N],Z;
vector < Query > v[N];vector < int > p[N];
vector<int>A;
pii s[N];

struct Block{//单点加，区间查。 
	int pos[N],lenth,tot,pre[N],lpos[N],rpos[N],Pre[N],Suf[N],n;
	//Pre,Suf:块内前后缀和，pre：块的前缀和。 
	inline void init(const int len){
		lenth=sqrt(len)*1.4;n=len;
		for(int i=1;i<=len;++i) pos[i]=(i-1)/lenth+1;
		for(int i=1;i<=pos[n];++i) lpos[i]=(i-1)*lenth+1,rpos[i]=i*lenth;
		rpos[pos[n]]=n;
	}
	inline void Add(int p,int v){
		int bel=pos[p];
		for(int i=p;i<=rpos[bel];++i) Pre[i]+=v;
		for(int i=lpos[bel];i<=p;++i) Suf[i]+=v;
		for(int i=bel;i<=pos[n];++i) pre[i]+=v;
	}
	inline int Ask(int l,int r){
		int st=pos[l],ed=pos[r];
		if(st==ed) return Pre[r]-(l==lpos[st]?0:Pre[l-1]);
		else return Suf[l]+Pre[r]+pre[ed-1]-pre[st];
	}
}b;

struct Block2{//对区间分块 
	const int lenth=800;
	int pos[N],tot,pre[N],lpos[N],rpos[N];
	inline void chkmax(int &x,const int y){(x<y)&&(x=y);}
	inline void init(const int len){
		for(int i=1;i<=len;++i) pos[i]=(i-1)/lenth+1;
		for(int i=1;i<=pos[len];++i) lpos[i]=(i-1)*lenth+1,rpos[i]=i*lenth;
		rpos[pos[m]]=m;
	}
	inline bool check(int l,int r){return pre[l]>=r;} 
	inline void Deal(int id){
		for(int i=1;i<=n;++i) pre[i]=0;
		for(int i=lpos[id];i<=rpos[id];++i) chkmax(pre[s[i].fi],s[i].sec);
		for(int i=1;i<=n;++i) chkmax(pre[i],pre[i-1]);
		for(int i:A){//遍历颜色 
			int res=0;
			int len=p[i].size(),l=0,r=-1;
			for(l=0;l<len;++l){
				if(r<l) r=l-1;
				while(r<len-1&&check(p[i][l],p[i][r+1])) ++r;
				chkmax(res,r-l+1);
			}
			for(auto j:v[i]) if(j.l<=lpos[id]&&rpos[id]<=j.r) chkmax(ans[j.id],res);
		}
	}
	inline void Calc(int l,int r,int id){for(int i=l;i<=r;++i) ans[id]=max(ans[id],b.Ask(s[i].fi,s[i].sec));}
	inline void Do(){
		for(int i=1;i<=pos[m];++i) Deal(i);
		for(int i:A){
			for(auto j:p[i]) b.Add(j,1);
			for(auto j:v[i]){
				if(pos[j.l]==pos[j.r]) Calc(j.l,j.r,j.id);
				else {
					int st=pos[j.l],ed=pos[j.r];
					Calc(j.l,rpos[st],j.id);Calc(lpos[ed],j.r,j.id);
				}
			}
			for(auto j:p[i]) b.Add(j,-1);
		}
	}
}B;

int main(){
	cin>>n>>m>>q;
	for(int i=1;i<=n;++i) cin>>a[i],++ct[a[i]];
	for(int i=1;i<=m;++i) cin>>s[i].fi>>s[i].sec;
	for(int i=1;i<=n;++i) p[a[i]].emplace_back(i);
	for(int i=1,x,y,z;i<=q;++i){cin>>x>>y>>z;v[z].emplace_back((Query){x,y,i});}
	for(int i=1;i<=n;++i){
		if(v[i].empty()||!ct[i]) continue;
		A.emplace_back(i);
	}
	b.init(n);B.init(m);B.Do();
	for(int i=1;i<=q;++i) cout<<ans[i]<<'\n';
	return 0;
}
```
