强制在线，于是考虑分块。 

知道有一种东西可以做平衡树有交并，用其处理出每个块对应的 $f:[0,100000]\rightarrow [0,100000]$ 的映射。

散块暴力，时间复杂度 $O(n\sqrt n+n\log^2 n)$，空间 $O(n\sqrt n)$，$n,V$ 同阶。

实现上，块长调大是好的，我开到 $5000$ 才过去，可以看出来常数非常大。

需要注意的是：
1. 平衡树有交并需要特别考虑重复元素否则会假掉，推荐给每个点随机一个第二权值。
2. 建树暴力建复杂度是 $O(n\sqrt n\log V)$，非常愚蠢。

还有要注意别忘记 pushdown，不然也会出锅。

```cpp
#include<bits/stdc++.h>

using namespace std;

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
#define endl '\n'
#define cin Fastio :: cin
#define cout Fastio :: cout

const int N=1e5+10,B=5010;
int a[N],n,m,las;

mt19937 rnd(time(NULL));
#define rev(k,i) t[k].rev[i]
struct FHQ{
	struct Key{
		int val,id;
		Key(int val=0,int id=0):val(val),id(id){;}
		inline void revs(){val=-val;id=-id;}
		inline void adds(int v){val+=v;id+=v;}
		bool operator <(const Key &t)const{return val==t.val?id<t.id:val<t.val;}
	};
	struct node{
		int ch[2],key,tag,add;Key val;
		node(int c0=0,int c1=0,int _key=0,int _tag=0,int _add=0,Key _val=Key()){
			ch[0]=c0,ch[1]=c1,key=_key,tag=_tag,add=_add,val=_val;
		}
		#define ch(k,i) tr[k].ch[i]
		#define val(k) tr[k].val
		#define key(k) tr[k].key
		#define tag(k) tr[k].tag
		#define add(k) tr[k].add
	}tr[N];
	int rev[N],rt,tot;
	inline void rever(int now){swap(ch(now,0),ch(now,1));tag(now)^=1;add(now)=-add(now);val(now).revs();}
	inline void Add(int now,int v){add(now)+=v;val(now).adds(v);}
	inline void pushdown(int now){
		if(tag(now)){rever(ch(now,0));rever(ch(now,1));tag(now)=0;}
		if(add(now)){Add(ch(now,0),add(now));Add(ch(now,1),add(now));add(now)=0;}
	}
	void split(int k,Key v,int &x,int &y){
		if(!k){x=y=0;return ;}
		pushdown(k);
		if(val(k)<v){x=k;split(ch(x,1),v,ch(x,1),y);}
		else {y=k;split(ch(y,0),v,x,ch(y,0));}
	}
	int merge(int x,int y){
		if(!x||!y) return x|y;
		if(key(x)<key(y)){pushdown(x);ch(x,1)=merge(ch(x,1),y);return x;}
		else{pushdown(y);ch(y,0)=merge(x,ch(y,0));return y;}
	}
	int Merge(int x,int y){
		if(!x||!y) return x|y;
		if(key(x)>key(y)) swap(x,y);
		int tx,ty;pushdown(x);pushdown(y);
		split(y,val(x),tx,ty);
		ch(x,0)=Merge(ch(x,0),tx);
		ch(x,1)=Merge(ch(x,1),ty);
		return x;
	}
	inline void Operate(int v){
		Key w=Key(v,100000000);
		int x,y;split(rt,w,x,y);
		rever(x);Add(x,v);Add(y,-v);
		rt=Merge(x,y);
	}
	inline int Newnode(int v){key(++tot)=rnd();val(tot)=Key(v,rnd());return tot;}
	inline void ins(int v){rt=merge(rt,Newnode(v));}
	void dfs(int now){
		pushdown(now);rev[now-1]=val(now).val;
		if(ch(now,0)) dfs(ch(now,0));
		if(ch(now,1)) dfs(ch(now,1));
	}
	inline void build(const int len=1e5){
		for(int i=0;i<=len;++i) ins(i);
	}
	inline void init(int l,int r,const int len=1e5){
		for(int i=l;i<=r;++i) Operate(a[i]);
		dfs(rt);
	}
}t[32],tmp;
int pos[N],lpos[N],rpos[N],tot;

inline void Calc(int &x,int v){x=(x>=v?x-v:v-x);}
inline int ask(int l,int r,int v){
	if(v<0||l>r||r>n) exit(0);
	int st=pos[l],ed=pos[r];
	if(st==ed){for(int i=l;i<=r;++i) Calc(v,a[i]);}
	else {
		for(int i=l;i<=rpos[st];++i) Calc(v,a[i]);
		for(int i=st+1;i<ed;++i) v=rev(i,v);
		for(int i=lpos[ed];i<=r;++i) Calc(v,a[i]);
	}
	return v;
}

int main(){
	cin>>n>>m;for(int i=1;i<=n;++i) cin>>a[i];
	tmp.build();
	for(int i=1;i<=n;++i){
		pos[i]=(i-1)/B+1;
		if(!lpos[pos[i]]) lpos[pos[i]]=i,rpos[pos[i]-1]=i-1;
	}
	rpos[tot=(n-1)/B+1]=n;
	for(int i=1;i<=tot;++i) t[i]=tmp,t[i].init(lpos[i],rpos[i]);
	for(int i=1,l,r,v;i<=m;++i){
		cin>>l>>r>>v;l^=las;r^=las;v^=las;
		cout<<(las=ask(l,r,v))<<'\n';
	}
	return 0;
}


```
