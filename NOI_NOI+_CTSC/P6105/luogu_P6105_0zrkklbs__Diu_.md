给出一个和其他题解不同的会被卡空间的做法。

我们同样先把询问转成 $i+j\ge C$ 和 $i+j<C$ 两个部分。对于 $i+j\ge C$ 的，我们找全局最大次大即可。

对于 $i+j<C$ 的，我们考虑对于每个 $i$，找到满足 $i+j<C$ 的最大的 $j$，然后对所有 $i$ 统计答案。

考虑把信息放在值域上，每个数 $i$ 在位置 $i$ 插入作为一类点，在位置 $C-i$ 插入作为二类点。这样做的好处是什么呢？这样对于每个一类点 $i$，其满足 $i+j<C$ 的最大的 $j$ 既是最小的比它大的二类点。这样我们可以用值域线段树维护。复杂度为 $O(n\log V)$，缺点是需要动态开点，空间也是 $O(n\log V)$。

但是有个问题，题目要求 $i\not=j$，这可以通过维护最大次大解决。具体来说，线段树上每个节点维护最大次大的第一类点和最小次小的第二类点即可。

```cpp
struct node{
	int x,y;
	node(int xx=-1,int yy=-1){x=xx,y=yy;}
};
node operator+(node a,node b){
	if(b.x!=-1){
		if(a.x==-1)a.x=b.x;
		else if(a.y==-1)a.y=b.x;
	}
	if(b.y!=-1){
		if(a.x==-1)a.x=b.y;
		else if(a.y==-1)a.y=b.y;
	}
	return a;
}
int operator*(node a,node b){
	if(a.x==-1||b.x==-1)return 0;
	if(a.x!=b.x)return a.x+b.x;
	else if(a.y!=-1&&b.y!=-1)return max(a.x+b.y,a.y+b.x);
	else if(a.y!=-1)return a.y+b.x;
	else if(b.y!=-1)return a.x+b.y;
	return 0;
}
```

但是本题空间限制 128M，无法通过。我尝试了底层分块，具体而言，对于区间 $\le B$ 的情况直接暴力处理，每一位每一类点信息只有 $3$，因此用三进制数储存压缩空间，但是还是无法通过本题。

接下来我们还有两个方案。一个是我们采用动态开点线段树的虚树写法即可把空间做到线性。也就是如果一个点只有一个儿子，那么它没必要存在。感兴趣的同学可以实现一下。

另一个是我们发现其实我们只需要一个支持单点修和 `pushup`，我们可以把线段树换成随便一个平衡树即可做到空间线性。

实测 fhq 被卡到趋势，但是 splay 抖一抖能过。splay 的常数其实并不大，并且这题相当于没有查询，splay 表现得会更加优秀。感谢 bdzzj 帮忙卡常。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+10;
int n,C;
int tot,rt;
int c1[N],c2[N],mx[N],val[N],L[N],R[N],fa[N];
struct node{
	int x,y;
	node(int xx=-1,int yy=-1){x=xx,y=yy;}
};
node lm[N],rm[N];
inline node operator+(node a,node b){
	if(b.x!=-1){
		if(a.x==-1)a.x=b.x;
		else if(a.y==-1)a.y=b.x;
	}
	if(b.y!=-1&&a.y==-1)a.y=b.y;
	return a;
}
inline int operator*(node a,node b){
	if(a.x==-1||b.x==-1)return 0;
	if(a.x!=b.x)return a.x+b.x;
	else if(a.y!=-1&&b.y!=-1)return max(a.x+b.y,a.y+b.x);
	else if(a.y!=-1)return a.y+b.x;
	else if(b.y!=-1)return a.x+b.y;
	return 0;
}
int cntt=0;
inline void up(int x){
	cntt++;
	rm[x].x=c1[x]>0?val[x]:-1;
	rm[x].y=c1[x]>1?val[x]:-1;
	lm[x].x=c2[x]>0?C-val[x]:-1;
	lm[x].y=c2[x]>1?C-val[x]:-1;
	mx[x]=0;
	if(L[x]){
		mx[x]=max(max(mx[x],mx[L[x]]),rm[L[x]]*lm[x]);
		rm[x]=rm[x]+rm[L[x]];
		lm[x]=lm[L[x]]+lm[x];
	}
	if(R[x]){
		mx[x]=max(max(mx[x],mx[R[x]]),rm[x]*lm[R[x]]);
		lm[x]=lm[x]+lm[R[x]];
		rm[x]=rm[R[x]]+rm[x];
	}
	return;
}
inline void pushup(int x){
	up(x);
	return; 
}
inline void rotate(int x){
	int f=fa[x];
	if(x==L[f]){
		L[f]=R[x];
		R[x]=f;
		if(f==rt) rt=x;
		else{
			if(fa[f]){
				if(f==L[fa[f]]) L[fa[f]]=x;
				else R[fa[f]]=x;
			}
		}
		fa[x]=fa[f];
		if(L[f]) fa[L[f]]=f;
		fa[f]=x;
		pushup(f);
		pushup(x);
//		if(fa[x]) pushup(fa[x]);
	}else{
		R[f]=L[x];
		L[x]=f;
		if(f==rt) rt=x;
		else{
			if(fa[f]){
				if(f==L[fa[f]]) L[fa[f]]=x;
				else R[fa[f]]=x;
			}
		}
		fa[x]=fa[f];
		if(R[f]) fa[R[f]]=f;
		fa[f]=x;
		pushup(f);
		pushup(x);
//		if(fa[x]) pushup(fa[x]);
	}
	return;
}
inline void splay(int x){
	while(fa[x]){
		int f=fa[x];
		if(fa[f]){
			if((L[fa[f]]==f)==(L[f]==x)) rotate(f);
			else rotate(x);
		}
		rotate(x);
	}
	return;
}
void inserts(int &rt,int f,int x,int tp,int v){
	if(!rt){
		rt=++tot;
		val[rt]=x;
		fa[rt]=f;
		if(tp==1) c1[rt]+=v;
		else c2[rt]+=v;
		pushup(rt);
		splay(rt);
		return;
	}
	if(x==val[rt]){
		if(tp==1) c1[rt]+=v;
		else c2[rt]+=v;
		pushup(rt);
		splay(rt);
		return;
	}
	if(x>val[rt]) inserts(R[rt],rt,x,tp,v);
	else inserts(L[rt],rt,x,tp,v);
	return;
}
inline void upd(int tp,int x,int v){
	inserts(rt,0,x,tp,v);
	return;
}
namespace IO{
	const int sz=1<<20;
	char a[sz+5],b[sz+5],*p1=a,*p2=a,*t=b,p[105];
	inline char gc(){
		return p1==p2?(p2=(p1=a)+fread(a,1,sz,stdin),p1==p2?EOF:*p1++):*p1++;
	}
	template<class T> inline void gi(T& x){
		int f=1;
		x=0; char c=gc();
		for(;c<'0'||c>'9';c=gc()) if(c=='-') f*=-1;
		for(;c>='0'&&c<='9';c=gc())
			x=x*10+(c-'0');
		x*=f;
		return;
	}
	inline void flush(){fwrite(b,1,t-b,stdout),t=b; }
	inline void pc(char x){*t++=x; if(t-b==sz) flush(); }
	template<class T> inline void pi(T x,char c='\n'){
		if(x==0) pc('0'); int t=0;
		if(x<0) pc('-'),x*=-1;
		for(;x;x/=10) p[++t]=x%10+'0';
		for(;t;--t) pc(p[t]); pc(c);
		return;
	}
	struct F{~F(){flush();}}f; 
}
using IO::gi;
using IO::pi;
using IO::pc;
struct my_set{
	int size;
	priority_queue<int> q,qd;
	inline void insert(int x){
		q.push(x);
		size++;
		return;
	}
	inline void erase(int x){
		qd.push(x);
		size--;
		return;
	}
	inline void clears(){
		while(!qd.empty()&&q.top()==qd.top()){
			q.pop();
			qd.pop();
		}
		return;
	}
	inline int top(){
		clears();
		return q.top();
	}
	inline void pop(){
		clears();
		q.pop();
		size--;
		return;
	}
}s;
signed main(){
//	freopen("tr.in","r",stdin);
//	freopen("tr.out","w",stdout);
// 	n=5e5,C=1073741823;
	gi(n),gi(C);
	for(int ans=0,op,x;n--;){
// 		op=1,x=rand()<<14|rand();
		gi(op),gi(x),x^=ans;
		x%=C;
		if(op==1){
			s.insert(x);
			upd(1,x,1);
			upd(2,C-x,1);
		}else{
			s.erase(x);
			upd(1,x,-1);
			upd(2,C-x,-1);
		}
		if(s.size<=1){
			pc('E'),pc('E'),pc('\n'),ans=0;
		}else{
			int x=s.top();s.pop();int y=s.top();
			s.insert(x);
			ans=max((x+y)%C,mx[rt]);
			pi(ans);
		}
	}
//	cerr<<cntt<<endl;
}
/*
4 114514
1 6673
1 15745
1 2589
2 15745
*/
```
