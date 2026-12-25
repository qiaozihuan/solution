本文主要是对 gcwixsxr 大佬线段树思路的**程序实现**，使用 zkw 线段树实现的。

蒟蒻第一次写 zkw，程序架构实际上有很多缺陷，希望大佬指正。

思路重述：

对于加减操作在 $a$ 直接加减的那几位暴力修改，对于进退位，使用线段树找到往高位的第一个 0 或 1，然后区间翻转修改，压位。

细节非常多，重点在代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=3e7+50;
inline int qr() {
	int k=0,f=1;char ch=getchar();
	while(!isdigit(ch)) {if(ch=='-')f=-1;ch=getchar();}
	while(isdigit(ch)) {k=(k<<1)+(k<<3)+(ch^48);ch=getchar();}
	return k*f;
}
struct zkwseg{
	int lz[N/2],l0[N/2],l1[N/2];
	//lz是翻转的标记，对于叶子节点lz表示的是值
	//l0是往高位上最低的0，l1同理 
	const int p=1<<22,mi=p*16;
	//26位一压，p是zkw线段树最后一层的第一个节点 
	inline void push(int u) {
		//由于标记永久化，所以需要考虑孩子是不是会翻转，如果翻转，那么l0和l1正好相反 
		if(u<<1>=p||!lz[u<<1|1]) {
			l0[u]=l0[u<<1|1];
			l1[u]=l1[u<<1|1];
		}
		else {
			l0[u]=l1[u<<1|1];
			l1[u]=l0[u<<1|1];
		}
		//先用右儿子更新，再用左儿子，因为左儿子如果有值，那一定比右儿子更优 
		if(u<<1>=p||!lz[u<<1]) {
			if(~l0[u<<1]) l0[u]=l0[u<<1];//-1还不如不修改 
			if(~l1[u<<1]) l1[u]=l1[u<<1];
		}
		else {
			if(~l0[u<<1]) l1[u]=l0[u<<1];
			if(~l1[u<<1]) l0[u]=l1[u<<1];
		}		
	}
	inline void pushup(int u) {
		u>>=1;
		while(u) push(u),u>>=1;
	}
	int ask0(int u) {
		bool c=0;
		for(int x=u>>1;x;x>>=1) if(lz[x]) c^=1;//询问的是真实值，所以必须对标记永久化处理 
		if((~l0[u])&&!c) return l0[u];
		if((~l1[u])&&c) return l1[u];		
		while(u) {
			if((u&1)==0) {//只有当u是左儿子的时候，才会更新u的兄弟 
				if(u<p&&lz[u+1]) c^=1;//看看兄弟本身有没有标记 
				if((~l0[u+1])&&!c) return l0[u+1];
				if((~l1[u+1])&&c) return l1[u+1];
				if(u<p&&lz[u+1]) c^=1;//得把兄弟的标记删除 
			}
			u>>=1;if(lz[u]) c^=1;
		}
	}
	int ask1(int u) {//跟上面几乎一样 
		bool c=0;
		for(int x=u>>1;x;x>>=1) if(lz[x]) c^=1;
		if((~l1[u])&&!c) return l1[u];
		if((~l0[u])&&c) return l0[u];
		while(u) {
			if((u&1)==0) {
				if(u<p&&lz[u+1]) c^=1;
				if((~l0[u+1])&&c) return l0[u+1];
				if((~l1[u+1])&&!c) return l1[u+1];
				if(u<p&&lz[u+1]) c^=1;
			}
			u>>=1;if(lz[u]) c^=1;
		}
		exit(-1);//题目保证一定合法，所以不会出现找不到退位的1 
	}
	void reves(int u,int o) {
		//左端点u一定是从第0位开始（因为刚进位或退位） 
		int v=p+o/26,i=o%26;
		lz[v]^=(1<<(i+1))-1;
		find(v);
		if(u==v) {pushup(v);return ;}
		lz[u]^=mi-1;
		swap(l1[u],l0[u]);
		while(u^v^1) {
			if((u&1)==0) {//这个位运算恶心死我了，&必须加括号 
				if(u>=p) lz[u+1]^=mi-1,swap(l0[u+1],l1[u+1]);//叶子节点特判 
				else lz[u+1]^=1;
			}
			if(v&1) {
				if(v>=p) lz[v-1]^=mi-1,swap(l0[v-1],l1[v-1]);
				else lz[v-1]^=1;
			}
			u>>=1,v>>=1;push(u),push(v);//每次必须pushup，因为l0和l1改变了 
		}
		pushup(u);//记得整体翻转完以后pushup 
	}
	inline void find(int u) {//这个函数是更新加减完以后的l数组 
		//注意这里不用考虑标记永久化，因为是在标记之下进行更新 
		l0[u]=l1[u]=-1;
		for(int i=1<<25,j=25;j>=0;j--,i>>=1) 
			if(lz[u]&i) l1[u]=(u-p)*26+j;
			else l0[u]=(u-p)*26+j;
	}
	void change(int a,int b) {
		bool fu=0;int j=0;//j表示进退位 
		if(a<0) fu=1,a=-a;
		int u=p+b/26,i=b%26;
		//整个程序都一样，u表示压完位在线段树所在的叶子节点，i表示在这个节点的第几位 
		while(a) {
			bool c=0;
			for(int x=u>>1;x;x>>=1) if(lz[x]) c^=1;
			if(c) lz[u]^=mi-1;//查询真实值，标记永久化 
			lz[u]+=j,j=0;
			int y=(26-i);
			if(fu) {
				lz[u]-=(a-(a>>y<<y))<<i;
				if(lz[u]<0) lz[u]+=mi,j=-1;
			}
			else {
				lz[u]+=(a-(a>>y<<y))<<i;
				if(lz[u]>=mi) j=1,lz[u]-=mi; 
			}
			if(c) lz[u]^=mi-1;
			find(u);pushup(u);
			a>>=y,++u,i=0;
		}
		if(j==1) reves(u,ask0(u));
		else if(j==-1) reves(u,ask1(u));
	}
	void ask(int x) {
		int u=p+x/26,i=x%26;
		bool o=lz[u]&(1<<i);
		u>>=1;
		while(u) {
			if(lz[u]) o^=1;
			u>>=1;
		}
		if(o) puts("1");
		else puts("0");
	}
}T;
int n,op,a,b;
int main() {
	memset(T.l1,-1,sizeof T.l1);
	for(int i=T.p;i<T.p*2;i++) T.l0[i]=(i-T.p)*26;
	for(int y=T.p>>1;y;y>>=1) {
		for(int i=y;i<y*2;i++)
			T.l0[i]=T.l0[i<<1];
	}//初始化，我开始忘了（ 
	n=qr();qr(),qr(),qr();
	while(n--) {
		op=qr(),a=qr();
		if(op==1) {
			b=qr();
			T.change(a,b);
		}
		else T.ask(a);
	}
	return 0;
}
```
应该是我是实现的太差，常数非常大，很慢。
