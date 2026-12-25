非常容易想到的做法是每一位建一个线段树，然后维护位运算。此时，我们只需要维护区间中 $1$ 的个数即可。不难发现，在每一位上，所有的操作都可以视作原封不动、翻转、置 $0$、置 $1$ 四种操作。故维护懒标记即可。
```cpp
#include<bits/stdc++.h>
template<typename T,typename mark_type,int length>
struct segment_tree{
	T a[length<<2],original_data[length];
	mark_type tag[length<<2];
	void pushup(int t){
		a[t]=a[t<<1]+a[t<<1|1];
	}void pushdown(int t,int len){
		if(tag[t].mark()){
			a[t<<1]=tag[t].calc(a[t<<1],len-len/2);
			a[t<<1|1]=tag[t].calc(a[t<<1|1],len/2);
			tag[t<<1]=tag[t<<1]+tag[t];
			tag[t<<1|1]=tag[t<<1|1]+tag[t];
			tag[t].clear();
		}
	}
	void maintain(int t,int l,int r,int p,T x,int maintain_all){
		if(l==r)a[t]=maintain_all?original_data[l]:x;
		else{
			pushdown(t,r-l+1);
			int mid=l+r>>1;
			if(p<=mid||maintain_all)maintain(t<<1,l,mid,p,x,maintain_all);
			if(p>mid||maintain_all)maintain(t<<1|1,mid+1,r,p,x,maintain_all);
			pushup(t);
		}
	}void update_interval(int t,int l,int r,int L,int R,mark_type update_mark){
		if(l>=L&&r<=R)tag[t]=tag[t]+update_mark,a[t]=update_mark.calc(a[t],r-l+1);
		else{
			pushdown(t,r-l+1);
			int mid=l+r>>1;
			if(mid>=L)update_interval(t<<1,l,mid,L,R,update_mark);
			if(mid<R)update_interval(t<<1|1,mid+1,r,L,R,update_mark);
			pushup(t);
		}
	}void query(int t,int l,int r,int a_,int b_,T&return_value){
		if(a_<=l&&r<=b_)return_value=return_value+a[t];
		else{
			pushdown(t,r-l+1);
			int mid=l+r>>1;
			if(a_<=mid)query(t<<1,l,mid,a_,b_,return_value);
			if(b_>mid)query(t<<1|1,mid+1,r,a_,b_,return_value);
		}
	}
};
struct mark_type{
	int tag;
	mark_type operator+(mark_type rhs){
		const int g[4][4]={{0,1,2,3},{1,0,2,3},{2,3,2,3},{3,2,2,3}};
		return mark_type{g[tag][rhs.tag]};
	}inline void clear(){tag=0;}
	inline bool mark(){return tag;}
	inline int calc(int lhs,int len){
		switch(tag){
		case 0:return lhs;
		case 1:return len-lhs;
		case 2:return 0;
		default:return len;
	}}
};
inline mark_type get_mark(char c,int rhs){
	const int g[4][2]={{0,1},{2,0},{0,0},{0,3}};
	return mark_type{g[c%4][rhs]};
}inline int get_result(int ones,int len,char c){
	switch(c){
	case'A':return ones==len;
	case'O':return ones;
	case'X':return ones&1;
	}
}

using namespace std;
int N,M,Q;
segment_tree<int,mark_type,1<<19>ST[63];
string s[1<<19];
long long x;
int main(){
	cin>>N>>M>>Q;
	for(int i=1;i<=N;i++){
		cin>>x;
		for(int _=0;_<63;_++)ST[_].original_data[i]=!!(x&(1ll<<_));
	}for(int _=0;_<63;_++)ST[_].maintain(1,1,N,2009,2009,1);
	for(int i=1;i<=M;i++)cin>>s[i];
	for(int _,l,r,op,i;Q--;){
		cin>>_>>l>>r>>op;
		if(_)for(cin>>x,i=0;i<63;i++)ST[i].update_interval(1,1,N,l,r,get_mark(s[op][i],!!(x&(1ll<<i))));
		else{
			long long res=0;
			for(int i=0;i<63;i++)if(int rt=0;ST[i].query(1,1,N,l,r,rt),get_result(rt,r-l+1,s[op][i]))res|=(1ll<<i);
			cout<<res<<endl;
		}
	}
}
```
考虑优化。首先发现这是超出空间限制的。所以我们把懒标记用更小的数据类型存储。把 $63$ 个线段树平铺展开，以增加缓存命中率；同时可以自底而上建树，省去对原始数据的存储。
```cpp
#include<bits/stdc++.h>
int N,M,Q,n,node;
char add_tag(char lhs,char rhs){
	const char g[4][4]={{0,1,2,3},{1,0,2,3},{2,3,2,3},{3,2,2,3}};
	return g[lhs][rhs];
}int calc(char tag,int lhs,int len){
	switch(tag){
		case 0:return lhs;
		case 1:return len-lhs;
		case 2:return 0;
		default:return len;
	}
}
template<typename T,int length>
struct segment_tree{
	T a[length<<7];
	char tag[length<<7];
	void pushup(int t){
		int ls=t<<1,rs=t<<1|1;
		for(int _=0;_<63;_++)a[t*63+_]=a[ls*63+_]+a[rs*63+_];
	}void pushdown(int p,int len){
		int ls=p<<1,rs=p<<1|1;
		for(int _=0;_<63;_++){
			int t=p*63+_,l=ls*63+_,r=rs*63+_;
			if(tag[t]){
				a[l]=calc(tag[t],a[l],len-len/2);
				a[r]=calc(tag[t],a[r],len/2);
				tag[l]=add_tag(tag[l],tag[t]);
				tag[r]=add_tag(tag[r],tag[t]);
			}
		}for(int _=0;_<63;_++)tag[p*63+_]=0;
	}
	void build(){
		for(int j=n-1;j;j--)pushup(j);
	}
	void update_interval(int t,int l,int r,int L,int R,const char update_mark[63]){
		if(l>=L&&r<=R){
			for(int _=0;_<63;_++)
				if(char mk=update_mark[_];mk)a[t*63+_]=calc(mk,a[t*63+_],r-l+1),tag[t*63+_]=add_tag(tag[t*63+_],mk);
		}
		else{
			pushdown(t,r-l+1);
			int mid=l+r>>1;
			if(mid>=L)update_interval(t<<1,l,mid,L,R,update_mark);
			if(mid<R)update_interval(t<<1|1,mid+1,r,L,R,update_mark);
			pushup(t);
		}
	}void query(int t,int l,int r,int a_,int b_,int return_value[63]){
		if(a_<=l&&r<=b_)
			for(int _=0;_<63;_++)return_value[_]+=a[t*63+_];
		else{
			pushdown(t,r-l+1);
			int mid=l+r>>1;
			if(a_<=mid)query(t<<1,l,mid,a_,b_,return_value);
			if(b_>mid)query(t<<1|1,mid+1,r,a_,b_,return_value);
		}
	}
};
inline char get_mark(char c,int rhs){
	const int g[4][2]={{0,1},{2,0},{0,0},{0,3}};
	return g[c%4][rhs];
}inline int get_result(int ones,int len,char c){
	switch(c){
		case'A':return ones==len;
		case'O':return ones;
		case'X':return ones&1;
	}
}

using namespace std;
segment_tree<int,1<<19>ST;
string s[1<<19];
long long x;
int main(){
	freopen("a.in","r",stdin);
	freopen("a.out","w",stdout);
	cin.tie(0)->sync_with_stdio(0);cout.tie(0);
	cin>>N>>M>>Q;
	for(n=1;n<N;n<<=1);
	node=n<<1;
	for(int i=1;i<=N;i++){
		cin>>x;
		for(int _=0;_<63;_++)ST.a[(n+i-1)*63+_]=((x>>_)&1ll)?1:0;
	}ST.build();
	for(int i=1;i<=M;i++)cin>>s[i];
	char update_mark[63];
	int query_out[63];
	for(int _,l,r,op,i;Q--;){
		cin>>_>>l>>r>>op;
		if(_){for(cin>>x,i=0;i<63;i++)update_mark[i]=get_mark(s[op][i],!!(x&(1ll<<i)));ST.update_interval(1,1,n,l,r,update_mark);}
		else{
			long long res=0;
			for(int _=0;_<63;_++)query_out[_]=0;
			ST.query(1,1,n,l,r,query_out);
			for(int i=0;i<63;i++)if(get_result(query_out[i],r-l+1,s[op][i]))res|=(1ll<<i);
			cout<<res<<endl;
		}
	}
}
```

但是这样还是多一个 $\mathcal O(\log V)$，导致最大的点需要 $5$ 倍于时间限制的时间才能跑完。考虑优化。我们改为维护区间与、或、异或和，然后查询的时候合并起来。同时，我们把懒标记做一下状态压缩。在应用懒标记的时候，只需要考虑四种操作对于三个和的影响即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
using ull=unsigned long long;
int N,M,Q,n,node;

const int g[4][4]={{0,1,2,3},{1,0,2,3},{2,3,2,3},{3,2,2,3}};


inline void split(ull L,ull H,ull&m0,ull&m1,ull&m2,ull&m3){
	m2=L&~H,m3=~L&H,m1=L&H,m0=~(m1|m2|m3);
}

struct Node{
	ull A,O,X,L,H;
} ;

template<typename T,int length>
struct segment_tree{
	Node a[length<<1];
	void pushup(int t){
		int ls=t<<1,rs=t<<1|1;
		a[t].A=a[ls].A&a[rs].A,a[t].O=a[ls].O|a[rs].O,a[t].X=a[ls].X^a[rs].X;
	}
	void apply(int p,ull L,ull H,int len){
		if(!(L|H))return;
		ull m0,m1,m2,m3,A,O,X,om0,om1,om2,om3,nm0,nm1,nm2,nm3;
		split(L,H,m0,m1,m2,m3);
		A=a[p].A,O=a[p].O,X=a[p].X;
		a[p].A=((A&m0)|(m3)|((~O)&m1)); a[p].O=((O&m0)|(m3)|((~A)&m1)); a[p].X=(X&(m0|m1));
		if(len&1){a[p].X^=m1;a[p].X|=m3;}
		if(!(a[p].L|a[p].H)){a[p].L=L; a[p].H=H; return;}
		split(a[p].L,a[p].H,om0,om1,om2,om3);
		split(L,H,nm0,nm1,nm2,nm3);
		ull res[4]={0,0,0,0},old[4]={om0,om1,om2,om3},nw[4]={nm0,nm1,nm2,nm3};
		for(int u=0;u<4;u++)for(int v=0;v<4;v++)res[g[u][v]]|=old[u]&nw[v];
		a[p].L=(res[1]|res[2]);
		a[p].H=(res[1]|res[3]);
	}
	void pushdown(int p,int len){
		if(!(a[p].L|a[p].H))return;
		int ls=p<<1,rs=p<<1|1;
		apply(ls,a[p].L,a[p].H,len-len/2);
		apply(rs,a[p].L,a[p].H,len/2);
		a[p].L=a[p].H=0;
	}
	void build(){
		for(int j=n-1;j;j--)pushup(j);
	}
	void update_interval(int t,int l,int r,int L,int R,ull tagL,ull tagH){
		if(l>=L&&r<=R)apply(t,tagL,tagH,r-l+1);
		else{
			pushdown(t,r-l+1);
			int mid=(l+r)>>1;
			if(mid>=L)update_interval(t<<1,l,mid,L,R,tagL,tagH);
			if(mid<R)update_interval(t<<1|1,mid+1,r,L,R,tagL,tagH);
			pushup(t);
		}
	}
	void query(int t,int l,int r,int L,int R,ull&A,ull&O,ull&X){
		if(L<=l&&r<=R){A&=a[t].A;O|=a[t].O;X^=a[t].X;}
		else{
			pushdown(t,r-l+1);
			int mid=(l+r)>>1;
			if(L<=mid)query(t<<1,l,mid,L,R,A,O,X);
			if(R>mid)query(t<<1|1,mid+1,r,L,R,A,O,X);
		}
	}
};

segment_tree<int,1<<19>ST;
string s[1<<19];
long long x;

inline void build_tag_masks(const string&op,ull x,ull&L,ull&H){
	ull mA=0,mO=0,mX=0;
	for(int i=0;i<63;i++){
		if(op[i]=='A')mA|=1ULL<<i;
		else if(op[i]=='O')mO|=1ULL<<i;
		else mX|=1ULL<<i;
	}
	ull m1=mX&x,m2=mA&~x,m3=mO&x;
	L=(m1|m2),H=(m1|m3);
}

int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cin>>N>>M>>Q;
	for(n=1;n<N;n<<=1); node=n<<1;
	for(int i=1;i<=N;i++){
		cin>>x; ull u=(ull)x;
		ST.a[n+i-1].A=u;
		ST.a[n+i-1].O=u;
		ST.a[n+i-1].X=u;
	}
	ST.build();
	for(int i=1;i<=M;i++)cin>>s[i];
	for(int typ,l,r,op;Q--;){
		cin>>typ>>l>>r>>op;
		if(typ){
			cin>>x; ull xm=(ull)x;
			ull L,H; build_tag_masks(s[op],xm,L,H);
			ST.update_interval(1,1,n,l,r,L,H);
		}else{
			ull A=(1ull<<63)-1,O=0,X=0;
			ST.query(1,1,n,l,r,A,O,X);
			ull mA=0,mO=0,mX=0;
			for(int i=0;i<63;i++){
				if(s[op][i]=='A')mA|=1ULL<<i;
				else if(s[op][i]=='O')mO|=1ULL<<i;
				else mX|=1ULL<<i;
			}
			ull ans=(A&mA)|(O&mO)|(X&mX);
			cout<<ans<<"\n";
		}
	}
}

```
