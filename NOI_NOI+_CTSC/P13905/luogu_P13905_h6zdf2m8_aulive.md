考虑暴力的写法，分别考虑每个二进制位的修改和查询，复杂度为 $O(q \log V\log n)$，显然过不了。

如果你做过 [P5354 由乃的 OJ](https://www.luogu.com.cn/problem/P5354) 就不难想到在位运算下每个位置独立，所以可以用一个 64 位整形加速整个二进制位的标记下传。查询的时候直接分别求出区间或/与/异或和，对每位分别算贡献的即可。

具体的，线段树里维护三个懒标记 `And_tag` `Or_tag` `Xor_tag`，并且保证任意时刻这三个标记不会作用在同一位上。

当对一个结点全局与时，只有 `And_tag` 上为 $0$ 的位置才会影响答案，把其他标记在被影响的位置上设为空即可。

当对一个结点全局或时，只有 `Or_tag` 上为 $1$ 的位置才会影响答案，把其他标记在被影响的位置上设为空即可。

当对一个结点全局异或时，在被异或影响的二进制位上，被或 $1$ 的位置会改成与 $0$，被与 $0$ 的位置会改成或 $1$。

对三个答案的更新和懒标记的更新差不多，详见代码。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
namespace fast_IO {
#define IOSIZE 100000
	char ibuf[IOSIZE], obuf[IOSIZE], *p1 = ibuf, *p2 = ibuf, *p3 = obuf;
#define getchar() ((p1==p2)and(p2=(p1=ibuf)+fread(ibuf,1,IOSIZE,stdin),p1==p2)?(EOF):(*p1++))
#define putchar(x) ((p3==obuf+IOSIZE)&&(fwrite(obuf,p3-obuf,1,stdout),p3=obuf),*p3++=x)
#define isdigit(ch) (ch>47&&ch<58)
#define isspace(ch) (ch<33)
	template<typename T> inline T read() { T s = 0; int w = 1; char ch; while (ch = getchar(), !isdigit(ch) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while (isdigit(ch)) s = s * 10 + ch - 48, ch = getchar(); return s * w; }
	template<typename T> inline bool read(T &s) { s = 0; int w = 1; char ch; while (ch = getchar(), !isdigit(ch) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while (isdigit(ch)) s = s * 10 + ch - 48, ch = getchar(); return s *= w, true; }
	template<typename T> inline void print(T x) { if (x < 0) putchar('-'), x = -x; if (x > 9) print(x / 10); putchar(x % 10 + 48); }
	inline bool read(char &s) { while (s = getchar(), isspace(s)); return true; }
	inline bool read(char *s) { char ch; while (ch = getchar(), isspace(ch)); if (ch == EOF) return false; while (!isspace(ch)) *s++ = ch, ch = getchar(); *s = '\000'; return true; }
	inline void print(char x) { putchar(x); }
	inline void print(char *x) { while (*x) putchar(*x++); }
	inline void print(const char *x) { for (int i = 0; x[i]; i++) putchar(x[i]); }
	inline bool read(std::string& s) { s = ""; char ch; while (ch = getchar(), isspace(ch)); if (ch == EOF) return false; while (!isspace(ch)) s += ch, ch = getchar(); return true; }
	inline void print(std::string x) { for (int i = 0, n = x.size(); i < n; i++) putchar(x[i]); }
	inline bool read(bool &b) { char ch; while(ch=getchar(), isspace(ch)); b=ch^48; return true; }
	inline void print(bool b) { putchar(b+48); }
	template<typename T, typename... T1> inline int read(T& a, T1&... other) { return read(a) + read(other...); }
	template<typename T, typename... T1> inline void print(T a, T1... other) { print(a), print(other...); }
	struct Fast_IO { ~Fast_IO() { fwrite(obuf, p3 - obuf, 1, stdout); } } io;
	template<typename T> Fast_IO& operator >> (Fast_IO &io, T &b) { return read(b), io; }
	template<typename T> Fast_IO& operator << (Fast_IO &io, T b) { return print(b), io; }
#define cout io
#define cin io
#define endl '\n'
} using namespace fast_IO;
#define piii tuple<int,int,int>
const int maxn=5e5;
const int maxq=1e5;
const int all=(1ull<<63)-1;
int a[maxn+5],n,m,q,Or[maxn+5],And[maxn+5],Xor[maxn+5];
char c;
struct SGT{
	struct node{
		int lef,rig,len;
		int And_ans,Or_ans,Xor_ans;
		int And_tag,Or_tag,Xor_tag;
	}tree[maxn<<2|1];//区间与/或/异或
	void pushup(int now){
		tree[now].And_ans=tree[now<<1].And_ans&tree[now<<1|1].And_ans;
		tree[now].Or_ans=tree[now<<1].Or_ans|tree[now<<1|1].Or_ans;
		tree[now].Xor_ans=tree[now<<1].Xor_ans^tree[now<<1|1].Xor_ans;
	}
	void And(int now,int x){
		tree[now].And_tag&=x;
		tree[now].Or_tag&=x;
		tree[now].Xor_tag&=x;
		
		tree[now].And_ans&=x;
		tree[now].Or_ans&=x;
		tree[now].Xor_ans&=x;
		//被置为0的全为0
	}
	void Or(int now,int x){
		tree[now].And_tag^=(tree[now].And_tag&x);
		tree[now].Or_tag|=x;
		tree[now].Xor_tag^=(tree[now].Xor_tag&x);
		
		tree[now].And_ans|=x;
		tree[now].Or_ans|=x;
		if(tree[now].len&1)tree[now].Xor_ans|=x;
		else tree[now].Xor_ans&=(all^x);
		//被置为0的全为0
	}
	void Xor(int now,int x){
		//若该bit被Or 1了,直接改成And 0
		//若该bit被And 0了,直接改成Or 1
		//剩下的部分只有Xor tag了
		int part1,part2;
		part1=(tree[now].And_tag^all)&x;
		part2=tree[now].Or_tag&x;
		tree[now].And_tag^=part1^part2;
		tree[now].Or_tag^=part1^part2;
		tree[now].Xor_tag^=x^part1^part2;
		
		part1=(tree[now].Or_ans^all);//求出区间全为0的bit
		part2=(tree[now].And_ans^all);//求出区间不全为1的bit
		tree[now].And_ans=(tree[now].And_ans&(all^x))^(x&part1);//没有被影响的位置+影响的位置中全为0的bit位
		tree[now].Or_ans=(tree[now].Or_ans&(all^x))^(x&part2);//没有被影响的位置+影响的位置中不全为1的bit位
		if(tree[now].len&1)tree[now].Xor_ans^=x;
	}
	void pushdown(int now){
		//保证同一时期,And_tag和Or_tag和Xor_tag不会在同一位上作用
		if(tree[now].And_tag!=all){
			And(now<<1,tree[now].And_tag);
			And(now<<1|1,tree[now].And_tag);
			tree[now].And_tag=all;
		}
		if(tree[now].Or_tag){
			Or(now<<1,tree[now].Or_tag);
			Or(now<<1|1,tree[now].Or_tag);
			tree[now].Or_tag=0;
		}
		if(tree[now].Xor_tag){
			Xor(now<<1,tree[now].Xor_tag);
			Xor(now<<1|1,tree[now].Xor_tag);
			tree[now].Xor_tag=0;
		}
	}
	void build(int now,int lef,int rig){
		tree[now].lef=lef,tree[now].rig=rig;
		tree[now].len=rig-lef+1;
		tree[now].And_tag=all,tree[now].Or_tag=0,tree[now].Xor_tag=0;
		if(lef==rig)return tree[now].And_ans=tree[now].Or_ans=tree[now].Xor_ans=a[lef],void();
		int mid=lef+rig>>1;
		build(now<<1,lef,mid);
		build(now<<1|1,mid+1,rig);
		pushup(now);
	}
	void modify(int now,int lef,int rig,int And_tag,int Or_tag,int Xor_tag){
		if(lef<=tree[now].lef&&tree[now].rig<=rig)return And(now,And_tag),Or(now,Or_tag),Xor(now,Xor_tag);
		pushdown(now);
		int mid=tree[now].lef+tree[now].rig>>1;
		if(lef<=mid)modify(now<<1,lef,rig,And_tag,Or_tag,Xor_tag);
		if(mid<rig)modify(now<<1|1,lef,rig,And_tag,Or_tag,Xor_tag);
		pushup(now);
	}
	piii query(int now,int lef,int rig){
		if(lef<=tree[now].lef&&tree[now].rig<=rig)return make_tuple(tree[now].And_ans,tree[now].Or_ans,tree[now].Xor_ans);
		pushdown(now);
		int mid=tree[now].lef+tree[now].rig>>1;
		if(lef<=mid&&mid<rig){
			auto[res1,res2,res3]=query(now<<1,lef,rig);
			auto[ans1,ans2,ans3]=query(now<<1|1,lef,rig);
			return make_tuple(res1&ans1,res2|ans2,res3^ans3);
		}
		if(lef<=mid)return query(now<<1,lef,rig);
		if(mid<rig)return query(now<<1|1,lef,rig);
	}
}tree;
signed main(){
	cin>>n>>m>>q;
	for(int i=1;i<=n;i++)cin>>a[i];
	tree.build(1,1,n);
	for(int i=1;i<=m;i++){
		for(int k=0;k<63;k++){
			cin>>c;
			if(c=='A')And[i]^=(1ll<<k);
			if(c=='O')Or[i]^=(1ll<<k);
			if(c=='X')Xor[i]^=(1ll<<k);
		}
	}
	while(q--){
		int opt,l,r,bel,x;
		cin>>opt;
		if(opt==1){
			cin>>l>>r>>bel>>x;
			tree.modify(1,l,r,(x&And[bel])^(all^And[bel]),x&Or[bel],x&Xor[bel]);
		}else{
			cin>>l>>r>>bel;
			auto[ans1,ans2,ans3]=tree.query(1,l,r);
			cout<<(ans1&And[bel])+(ans2&Or[bel])+(ans3&Xor[bel])<<"\n";
		}
		
	}
	return 0;
}
```
