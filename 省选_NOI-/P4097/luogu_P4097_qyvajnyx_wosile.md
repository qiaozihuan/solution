李超线段树。

其实感觉这个线段树也没什么特别的。

昨天晚上发现自己没写过这道题，就来写一写。然后今天早上把这题过了，发现半个小时内怎么有 $20$ 个提交，哪个邪恶势力上课在讲这题啊。

既然是区间修改单点查询，我们考虑上大力线段树。每个区间维护区间某点处值最大的线段是一个很自然的想法，这个点取线段树上的 `mid` 即可。

然后很难受的一点是，修改标记的时候不能大力修改，如果直接把标记覆盖掉，可能被覆盖的线段虽然在 `mid` 处比新线段小，但是在某些地方比新线段大，直接覆盖掉的话这个信息就丢失了。

所以我们需要在覆盖标记的时候下传标记。

一种下传标记复杂度正确性的理解：如果在某个区间内一个线段完全覆盖另一个，就不用下传标记可以直接更新。更新某个区间标记的时候，我们只需要下传两个线段交点所在的那个区间即可。因为这两个线段的交点最多只有一个，所以每个区间下传标记最多只会下传到左右儿子中的一个，即总共下传 $O(h)=O(\log n)$ 次。在线段树上一个线段会被拆成 $O(\log n)$ 个线段，所以修改的复杂度是 $O(\log^2 n)$。

好像大家都喜欢标记永久化的写法，这道题里这样写常数显著更小而且可以做到 $O(\log n)$ 查询。但是我写了个用 `pushdown` 的，感觉非常好写。

这题对精度的要求没那么高，不用写分数来比较线段。

~~实际上我写的分数类常数太大直接 TLE 了。~~

```cpp
#include<bits/stdc++.h>
using namespace std;
#define eps 1e-8
namespace IO{
	int read(){
		int x=0,c=getchar(),f=1;
		while(c<'0' || c>'9'){
			if(c=='-')f=-1;
			c=getchar();
		}
		while(c>='0' && c<='9'){
			x=(x<<3)+(x<<1)+c-'0';
			c=getchar();
		}
		return f==1?x:-x;
	}
	void write(int x){
		if(x<0){
			putchar('-');
			write(-x);
			return;
		}
		if(x>9)write(x/10);
		putchar(x%10+48);
	}
	void write(int x,char div){
		write(x);
		putchar(div);
	}
	void write(const char *s){
		int pos=0;
		while(s[pos])putchar(s[pos++]);
	}
}
using namespace IO;
#define N 40000
struct seg{
	double k,b;
	int id;
	seg(){k=0,b=0,id=0;}
	seg(double k_,double b_,int id_):k(k_),b(b_),id(id_){}
	double f(int x){
		return k*x+b;
	}
}tag[200005];
inline bool cmp(seg x,seg y,int pos){
	// 比较两条线段在 x=pos 处的取值
	if(x.f(pos)-y.f(pos)>eps)return true;
	if(y.f(pos)-x.f(pos)>eps)return false;
	return x.id<y.id;
}
int stp=0,sdp=0,sqp=0;
inline void updtag(int l,int r,int x,seg s){
	int mid=(l+r)/2;
	if(cmp(s,tag[x],mid))swap(tag[x],s);
	if(cmp(s,tag[x],l))updtag(l,mid,x<<1,s);
	if(cmp(s,tag[x],r))updtag(mid+1,r,x<<1|1,s);
	// 显然两个 if 最多只会成立一个。若两个都成立会被 swap。
}
inline void pushdown(int l,int r,int x){
	// pushdown 挺好写的
	int mid=(l+r)/2;
	if(tag[x].id){
		updtag(l,mid,x<<1,tag[x]);
		updtag(mid+1,r,x<<1|1,tag[x]);
		tag[x]=seg(0,0,0);
	}
}
inline int query(int l,int r,int x,int pos){
	if(l==r)return tag[x].id;
	int mid=(l+r)/2;
	pushdown(l,r,x);
	if(pos<=mid)return query(l,mid,x<<1,pos);
	else return query(mid+1,r,x<<1|1,pos);
}
inline void upd(int l,int r,int x,int L,int R,seg s){
	if(L<=l && r<=R){
		updtag(l,r,x,s);
		return;
	}
	int mid=(l+r)/2;
	pushdown(l,r,x);
	if(L<=mid)upd(l,mid,x<<1,L,R,s);
	if(R>mid)upd(mid+1,r,x<<1|1,L,R,s);
}
int main(){
	int T=read(),lastans=0;
	int tot=0;
	while(T--){
		int op=read();
		if(op==0){
			int x=(read()+lastans-1)%39989+1;
			write(lastans=query(1,N,1,x),10);
		}
		else{
			int x0=(read()+lastans-1)%39989+1;
			int y0=(read()+lastans-1)%1000000000+1;
			int x1=(read()+lastans-1)%39989+1;
			int y1=(read()+lastans-1)%1000000000+1;
			if(x0>x1){
				swap(x0,x1);
				swap(y0,y1);
			}
			if(x0==x1)upd(1,N,1,x0,x1,seg(0,max(y0,y1),++tot));
			else{
				double tk=1.0*(y0-y1)/(x0-x1);
				double tb=y0-tk*x0;
				upd(1,N,1,x0,x1,seg(tk,tb,++tot));
			}
		}
	}
	return 0;
}
//quod erat demonstrandum
```
