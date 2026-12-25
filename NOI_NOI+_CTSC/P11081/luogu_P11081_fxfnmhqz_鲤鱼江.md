模拟赛题，放到了第三题，但是一直在冲数据结构。

题面写得比较清楚了，直接看解法。

先将前两个操作转化一下，方便起见，我们将第 $i$ 次操作进行的清空操作看作更新一行/列的时间戳，而能走一个点代表其时间戳不小于某个数。

这样可以用两个单点修改的线段树来维护，一个点的积雪小于等于 $k$，当且仅当其所在行和所在列的时间戳中，至少有一个大于等于 $i-k$。

然后我们来进行分类讨论，需要发现一个性质：如果我们要绕路，最多向一个方向绕，具体含义下面解释。

先看不绕路，则有四种情况：

以下约定：

第一种：走两次直接到。

![](https://cdn.luogu.com.cn/upload/image_hosting/27mdyf7i.png)

第二种：类似上面。

第三种：从中间找一条道走过去。

![](https://cdn.luogu.com.cn/upload/image_hosting/erjp7ijw.png)

第四种：类似上面。

现在看绕路，有四种绕法：

第一种：从上面绕出去。

![](https://cdn.luogu.com.cn/upload/image_hosting/fdguqx31.png)

剩下三种同理。

好了，无聊的分讨部分结束了，相当没有技术含量，只要盯死上面说的条件，代码无非就是繁琐了点。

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

const int N=1e6+10;
struct SegmentTree{
	#define ls now<<1
	#define rs now<<1|1
	int maxx[N<<2],minn[N<<2];
	inline void pushup(int now){
		maxx[now]=max(maxx[ls],maxx[rs]);
		minn[now]=min(minn[ls],minn[rs]);
	}
	void update(int now,int l,int r,int to,int v){
		if(l==r){maxx[now]=minn[now]=v;return ;}
		int mid=(l+r)>>1;
		if(mid>=to) update(ls,l,mid,to,v);
		else update(rs,mid+1,r,to,v);
		pushup(now);
	}
	int Max(int now,int l,int r,int x,int y){
		if(x<=l&&r<=y) return maxx[now];
		int mid=(l+r)>>1,res1=0,res2=0;
		if(mid>=x) res1=Max(ls,l,mid,x,y);
		if(mid<y) res2=Max(rs,mid+1,r,x,y);
		return max(res1,res2);
	}
	int Min(int now,int l,int r,int x,int y){
		if(x<=l&&r<=y) return minn[now];
		int mid=(l+r)>>1,res1=1e9,res2=1e9;
		if(mid>=x) res1=Min(ls,l,mid,x,y);
		if(mid<y) res2=Min(rs,mid+1,r,x,y);
		return min(res1,res2);
	}
	int Left(int now,int l,int r,int to,int v){
		if(maxx[now]<v) return 0;
		if(l==r) return l;
		int mid=(l+r)>>1,tmp=0;
		if(mid<to&&(tmp=Left(rs,mid+1,r,to,v))) return tmp;
		else return Left(ls,l,mid,to,v);
	}
	int Right(int now,int l,int r,int to,int v){
		if(maxx[now]<v) return 0;
		if(l==r) return l;
		int mid=(l+r)>>1,tmp=0;
		if(mid>=to&&(tmp=Right(ls,l,mid,to,v))) return tmp;
		else return Right(rs,mid+1,r,to,v);
	}
	void out(int now,int l,int r){
		if(l==r){cout<<maxx[now]<<' ';return ;}
		int mid=(l+r)>>1;out(ls,l,mid);out(rs,mid+1,r);
	}
}t1,t2;

int ti,n,m,q,k;

const int inf=1e9;
inline bool check(int x){return x>=ti-k;}
inline int get1(int x){return check(t1.Max(1,1,n,x,x));}
inline int get2(int x){return check(t2.Max(1,1,m,x,x));}

void Ask(){
//	t1.out(1,1,n);cout<<endl;
//	t2.out(1,1,m);cout<<endl;
	int x1,x2,y1,y2;
	cin>>x1>>y1>>x2>>y2>>k;
	int xl=min(x1,x2),xr=max(x1,x2);
	int yl=min(y1,y2),yr=max(y1,y2);
	int fg1=(get1(x1)||check(t2.Min(1,1,m,yl,yr)));
	int fg2=(get2(y1)||check(t1.Min(1,1,n,xl,xr)));
	int fg3=(get1(x2)||check(t2.Min(1,1,m,yl,yr)));
	int fg4=(get2(y2)||check(t1.Min(1,1,n,xl,xr)));
	if((!fg1&&!fg2)||(!fg3&&!fg4)){cout<<-1<<endl;return ;}
	if(x1==x2&&y1==y2){cout<<0<<endl;return ;}
	else if(fg1&&fg4) cout<<(xr-xl+yr-yl)<<endl;
	else if(fg2&&fg3) cout<<(xr-xl+yr-yl)<<endl;
	else if(fg1&&fg3&&check(t2.Max(1,1,m,yl,yr))) cout<<(xr-xl+yr-yl)<<endl;
	else if(fg2&&fg4&&check(t1.Max(1,1,n,xl,xr))) cout<<(xr-xl+yr-yl)<<endl;//不绕路
	else {
//		cout<<114514<<endl;
		int res=inf;
		int pos=t1.Left(1,1,n,xl,ti-k);
		if(pos) if((check(t1.Min(1,1,n,pos,xr)))||(get2(y2)&&get2(y1))) res=min(res,(xr-xl+yr-yl)+((xl-pos)*2));
		pos=t1.Right(1,1,n,xr,ti-k);
		if(pos) if((check(t1.Min(1,1,n,xl,pos)))||(get2(y2)&&get2(y1))) res=min(res,(xr-xl+yr-yl)+((pos-xr)*2));
		pos=t2.Left(1,1,m,yl,ti-k);
		if(pos) if((check(t2.Min(1,1,m,pos,yr)))||(get1(x1)&&get1(x2))) res=min(res,(xr-xl+yr-yl)+((yl-pos)*2));
		pos=t2.Right(1,1,m,yr,ti-k);
		if(pos) if((check(t2.Min(1,1,m,yl,pos)))||(get1(x1)&&get1(x2))) res=min(res,(xr-xl+yr-yl)+((pos-yr)*2));
		if(res==inf) cout<<-1<<endl;
		else cout<<res<<endl;
	}
}

int main(){
	cin>>n>>m>>q;
	for(int i=1,op,x;i<=q;++i){
		cin>>op;++ti;
		if(op==1){cin>>x;t1.update(1,1,n,x,i);}
		else if(op==2){cin>>x;t2.update(1,1,m,x,i);}
		else Ask();
	}
	return 0;
}
```
