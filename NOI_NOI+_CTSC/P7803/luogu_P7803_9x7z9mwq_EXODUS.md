# Part 1：前言
比较新颖的一个题。

# Part 2：正文

首先观察题目中操作的性质。设对于一对串 $(s,t)$，进行题目中所述操作为 $\text{cross}(s,t)$，那么对于两个串 $s,t$，有 $\text{cross}(\text{cross}(s,t),t)=s$，因此我们猜测能表示的串不会很多。但很不幸的是，$\text{cross}$ 不满足结合律，所以我们无法直接说明所得的串不多。

因此，我们考虑把 $\text{cross}$ 操作映射成一个熟悉的有结合律的操作。首先注意到 $\text{cross}$ 操作对位独立，所以我们考虑对每一个字符分别考虑。设将 $\texttt{J}$ 映射为 $x$，$\texttt{O}$ 映射为 $y$，$\texttt{I}$ 映射为 $z$，映射后的操作符为 $\circ$，那么题目中的要求可以被刻画为一下三个等式。
$$
\begin{cases}
x\circ x=y\circ z=z\circ y=x\\
y\circ y=x\circ z=z\circ x=x\\
z\circ z=x\circ y=y\circ x=x\\
\end{cases}
$$
首先注意到映射后的操作一定需要满足交换律。而另一个观察是出现了一个类似轮换式的等式关系，具有这种结构的二元运算在我们印象中只存在异或和模加，而异或是不满足 $x\circ x=x$ 的，故我们考虑模加。经过一些简单构造后，我们发现我们可以构造出如下映射。
$$
\begin{aligned}
&x=0,y=1,z=2\\
&x\circ y=(2x+2y)\bmod 3
\end{aligned}
$$
我们惊喜的发现，映射为如下操作后，我们可以说明经过 $\text{cross}$ 操作能生成的串不会很多了。

依然考虑每一位是独立的。那么对于一位 $i$，其一定可以表示为 $am_{A,i}+bm_{B,i}+cm_{C,i}$ 的形式，其中 $m_{c,i}$ 表示 $S_c$ 的第 $j$ 位按照上述规则映射后的结果。而运算是在模 $3$ 意义下进行的，故我们可以说明可以生成的串不会超过 $27$ 种，而实际上，串的种类数只有 $9$ 种，分别对应 $S_A,S_B,S_C,\text{cross}(A,B),\text{cross}(A,C),\text{cross}(B,C),\text{cross}(\text{cross}(A,B),C),\text{cross}((B,C),A),\text{cross}(\text{cross}(C,A),B)$。我们可以预处理出来以后把哈希值塞到一个集合里。

处理单次询问时直接处理出哈希值在集合里暴力查询，而修改相当于是修改串的哈希值，可以轻易的线段树维护。

时间复杂度 $O(Q(\log N+B))$，其中 $B=9$。



# Part 3：代码

~~出题人素质很差，卡了自然溢出哈希。~~

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
#define rep(i,l,r) for(int i(l);i<=(r);++i)
#define per(i,r,l) for(int i(r);i>=(l);--i)
#define eb emplace_back
#define Debug(...) fprintf(stderr,__VA_ARGS__)
typedef unsigned long long ull;
int read(){
	int ans=0,flg=1;
	char ch=getchar();
	while(!isdigit(ch)){if(ch=='-')flg=-1;ch=getchar();}
	while(isdigit(ch))ans=(ans<<3)+(ans<<1)+(ch^48),ch=getchar();
	return ans*flg;
}
template<typename T>
void read(T &x){
	x=0;T flg=1;
	char ch=getchar();
	while(!isdigit(ch)){if(ch=='-')flg=-1;ch=getchar();}
	while(isdigit(ch))x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
	x*=flg;
}
template<typename T,typename... Args>
void read(T &x,Args &...args){read(x),read(args...);}


const int N=2e5+7,base=13,mod=998244353;

struct Info{
	ull cur;
	Info(ull _cur=0):cur(_cur){}
	Info operator +(Info rhs){return Info((cur+rhs.cur)%mod);}
	Info operator *(Info rhs){return Info((cur*rhs.cur)%mod);}
	bool operator ==(Info rhs){return cur==rhs.cur;}
};

int n,Q;
char str[N];
vector<int>s[3];
vector<Info>bas,pwb,val[3];



vector<int> cross(vector<int> lhs,vector<int> rhs){
	vector<int>res(n+1);
	for(int i=1;i<=n;i++)res[i]=2*(lhs[i]+rhs[i])%3;
	return res;
}

Info calc(vector<int> cur){
	Info res=0;
	for(int i=1;i<=n;i++)res=res*base+cur[i];
	return res;
}

int key(char c){
	return (c!='J'?(c!='O'?2:1):0);
}

struct Sgt{
#define ls(k) ((k)<<1)
#define rs(k) (((k)<<1)|1)
	struct Tree{Info key;int len,tag;}t[N<<2];
	void pull(int k){
		t[k].key=t[ls(k)].key*pwb[t[rs(k)].len]+t[rs(k)].key;
	}
	void apply(int k,int v){
		t[k].key=val[v][t[k].len];
		t[k].tag=v;
	}
	void push(int k){
		if(t[k].tag!=-1)apply(ls(k),t[k].tag),apply(rs(k),t[k].tag),t[k].tag=-1;
	}
	void build(int l,int r,int k){
		t[k].len=r-l+1;t[k].tag=-1;
		if(l==r)return t[k].key=key(str[l]),void();
		int mid=(l+r)>>1;
		build(l,mid,ls(k));
		build(mid+1,r,rs(k));
		pull(k);
	}
	void modify(int l,int r,int k,int ql,int qr,int v){
		if(ql<=l&&r<=qr)return apply(k,v);
		int mid=(l+r)>>1;push(k);
		if(ql<=mid)modify(l,mid,ls(k),ql,qr,v);
		if(mid<qr)modify(mid+1,r,rs(k),ql,qr,v);
		pull(k);
	}
	Info query(){return t[1].key;}
#undef ls
#undef rs
}sgt;

bool solve(){
	Info res=sgt.query();
	// printf("%llu\n",res);
	if(find(bas.begin(),bas.end(),res)!=bas.end())return 1;
	return 0;
}

int main(){
	read(n);
	pwb.resize(n+1);
	pwb[0]=1;
	for(int i=1;i<=n;i++)pwb[i]=pwb[i-1]*base;
	for(int i=0;i<=2;i++){
		scanf("%s",str+1);
		s[i].resize(n+1);
		for(int j=1;j<=n;j++)s[i][j]=key(str[j]);
	}
	for(int i=0;i<=2;i++){
		val[i].resize(n+1);val[i][0]=0;
		for(int j=1;j<=n;j++)val[i][j]=val[i][j-1]*base+i;
	}
	bas.eb(calc(s[0]));
	bas.eb(calc(s[1]));
	bas.eb(calc(s[2]));
	bas.eb(calc(cross(s[0],s[1])));
	bas.eb(calc(cross(s[1],s[2])));
	bas.eb(calc(cross(s[0],s[2])));
	bas.eb(calc(cross(s[0],cross(s[1],s[2]))));
	bas.eb(calc(cross(s[1],cross(s[2],s[0]))));
	bas.eb(calc(cross(s[2],cross(s[0],s[1]))));
	
	// for(auto x:bas)printf("%llu\n",x);printf("\n");
	
	read(Q);
	scanf("%s",str+1);
	sgt.build(1,n,1);
	puts(solve()?"Yes":"No");
	for(int _=1,l,r;_<=Q;_++){
		char c;
		read(l,r),scanf("%c",&c);
		sgt.modify(1,n,1,l,r,key(c));
		puts(solve()?"Yes":"No");
	}
	return 0;
}

```

# Part 4：后文
最后稍微魔怔一下。

怎么高铁上网这么差/oh。怎么高铁上网这么差/oh。怎么高铁上网这么差/oh。怎么高铁上网这么差/oh。怎么高铁上网这么差/oh。怎么高铁上网这么差/oh。
