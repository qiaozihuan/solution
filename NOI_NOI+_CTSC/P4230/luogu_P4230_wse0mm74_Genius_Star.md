### 思路：

首先可以发现一个很明显的结论，如果 $[l,r]$ 是加强区间，则 $[l,r+1],[l,r+2],\cdots,[l,m]$ 都是加强区间。

那么考虑固定左端点 $l$，找到 $>l$ 的第一个 $r$ 满足 $[l,r]$ 是加强区间即可，因为 $r$ 肯定是单调不递减的，考虑走指针算法；如果当前没有环，则一直往右跳，这样至多走 $m$ 次。

对于判环问题，且支持动态加边减边，可以使用 LCT 维护。

但是题目要求的是每条边在加强区间出现的次数，所以考虑对于找到的 $[l,r]$ 区间是加强区间，且 $[l,r+1],[l,r+2],\cdots,[l,m]$ 都是加强区间，则 $[l,r]$ 范围内的边都会被覆盖 $m-r+1$ 次；

然后第 $r+1$ 条边被覆盖 $m-r$ 次，第 $r+2$ 条边被覆盖 $m-r-1$ 次，$\cdots$，第 $m$ 条边被覆盖一次，则区间 $[r+1,n]$ 相当于加上了一个首项为 $n-r$，公差为 $-1$ 的都等差序列。

上述等差序列加可以用二重差分 $O(1)$ 解决，具体实现看代码。

时间复杂度为 $O(M \log M)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef double db;
const ll N=200200;
inline ll read(){
    ll x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')
          f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=(x<<1)+(x<<3)+(c^48);
        c=getchar();
    }
    return x*f;
}
inline void write(ll x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)
	  write(x/10);
	putchar(x%10+'0');
}
ll n,ans=0,l=1,r=0;
ll a[N],b[N],d1[N],d2[N];
void add(ll l,ll r,ll v,ll d){
	if(l>r)
	  return ;
    d2[l]+=v;
    d2[l+1]+=d-v;
    d2[r+1]-=v+(r-l+1)*d;
    d2[r+2]+=v+(r-l)*d;
}
struct Node{
	ll son[2];
	ll fa;
	ll tag;
}X[N];
class LCT{
public:
	ll notroot(ll k){
		return X[X[k].fa].son[0]==k||X[X[k].fa].son[1]==k;
	}
	void push_down(ll k){
		if(X[k].tag){
			swap(X[k].son[0],X[k].son[1]);
			X[X[k].son[0]].tag^=1ll;
			X[X[k].son[1]].tag^=1ll;
			X[k].tag=0;
		}
	}
	void push_all(ll k){
		if(notroot(k))
		  push_all(X[k].fa);
		push_down(k);
	}
	void rotate(ll x){
		ll y=X[x].fa,z=X[y].fa;
		bool f=X[y].son[1]==x;
		if(notroot(y))
		  X[z].son[X[z].son[1]==y]=x;
		X[x].fa=z;
		X[y].son[f]=X[x].son[f^1ll];
		X[X[x].son[f^1ll]].fa=y;
		X[x].son[f^1ll]=y;
		X[y].fa=x;
	}
	void splay(ll x){
		push_all(x);
		while(notroot(x)){
			ll y=X[x].fa,z=X[y].fa;
			if(notroot(y)){
				if((X[y].son[0]==x)^(X[z].son[0]==y))
				  rotate(x);
				else
				  rotate(y);
			}
			rotate(x);
		}
	}
	void access(ll x){
		ll y=0;
		while(x){
			splay(x);
			X[x].son[1]=y;
			y=x;
			x=X[x].fa;
		}
	}
	void makeroot(ll x){
		access(x);
		splay(x);
		X[x].tag^=1ll;
	}
	void split(ll x,ll y){
		makeroot(x);
		access(y);
		splay(y);
	}
	ll findroot(ll x){
		access(x);
		splay(x);
		while(X[x].son[0]){
			push_down(x);
			x=X[x].son[0];
		}
		splay(x);
		return x;
	}
	void link(ll x,ll y){
		makeroot(x);
		X[x].fa=y;
	}
	void cut(ll x,ll y){
		split(x,y);
		X[x].fa=X[y].son[0]=0;
	}
}T;
int main(){
	n=read();
	for(int i=1;i<=n;i++){
		a[i]=read();
		b[i]=read();
	}
	for(int l=1;l<=n;l++){
		bool f=0;
		while(r<n){
			r++;
			if(T.findroot(a[r])==T.findroot(b[r])){
				f=1;
				break;
			}
			T.link(a[r],b[r]);
		}
		if(f){
            add(l,r,n-r+1,0);
            add(r+1,n,n-r,-1);
            --r;
		}
		else
		  break;
		T.cut(a[l],b[l]);
	}
	for(int i=1;i<=n;i++)
	  d1[i]=d1[i-1]+d2[i];
	for(int i=1;i<=n;i++){
		ans=ans+d1[i];
		write(ans);
		putchar(' ');
	}
	return 0;
}
```
