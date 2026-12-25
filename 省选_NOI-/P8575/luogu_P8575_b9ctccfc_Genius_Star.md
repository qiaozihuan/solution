### 思路：

~~简单板子题……~~

发现如果将这题拍在序列上做，就是一个**三维偏序**板子，所以考虑将这棵树拍成一个序列，容易发现可以用 dfs 序进行维护。

定义 $dfn_i$ 表示 $i$ 点的 dfs 序编号，那么对于 $x$ 子树内（不包含）的点在 dfs 序 $[dfn_i+1,dfn_i+siz_i-1]$ 范围内。

那么可以得出有贡献的点对 $(u,v)$ 满足的关系式：

$$Red_v \le Red_u$$

$$Blue_v \le Blue_u$$

$$dfn_u < dfn_v < dfn_v+siz_v-1$$

则我们用 cdq 分治计算一下即可。

时间复杂度为 $O(N \log^2 N)$。

~~可恶，出题人竟然卡树套树……~~

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define lowbit(x) x&(-x)
using namespace std;
typedef double db;
const int N=200200;
inline int read(){
    register int x=0,f=1;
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
inline void write(register int x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)
	  write(x/10);
	putchar(x%10+'0');
}
int n,sum;
int l[N],r[N],siz[N],ans[N];
vector<int> E[N];
void add(int u,int v){
	E[u].push_back(v);
	E[v].push_back(u);
}
struct Node{
	int a,b,l,r,id;
	inline bool operator<(const Node&rhs)const{
	    if(a!=rhs.a)
		  return a<rhs.a;
	    if(b!=rhs.b)
		  return b<rhs.b;
	    return l>rhs.l;
	}
}A[N];
bool cmp(const Node&a,const Node&b){
	if(a.b!=b.b)
	  return a.b<b.b;
	return a.l>b.l;
}
class BIT{
public:
	int a[N];
	inline void add(register int x,register int v){
		for(register int i=x;i<=n;i+=lowbit(i))
		  a[i]+=v;
	}
	inline int qurey(register int x){
	    int ans=0;
	    for(int i=x;i;i-=lowbit(i))
	      ans+=a[i];
	    return ans;
	}
}T;
void dfs(int u,int fa){
	l[u]=++sum;
	for(auto v:E[u]){
		if(v==fa)
		  continue;
		dfs(v,u);
	}
	r[u]=sum;
}
void cdq(int l,int r){
	if(l==r)
	  return ;
	int mid=(l+r)>>1;
	cdq(l,mid);
	cdq(mid+1,r);
	sort(A+l,A+mid+1,cmp);
	sort(A+mid+1,A+r+1,cmp);
	int i=l,j=mid+1;
	for(;j<=r;j++){
		while(i<=mid&&A[i].b<=A[j].b){
			T.add(A[i].l,1);
			i++;
		}
		ans[A[j].id]+=T.qurey(A[j].r)-T.qurey(A[j].l-1);
	}
	for(int j=l;j<i;++j)
	  T.add(A[j].l,-1);
}
int main(){
	n=read();
	for(int u,v,i=1;i<n;i++){
		u=read(),v=read();
		add(u,v);
	}
	dfs(1,0);
	for(int i=1;i<=n;i++)
	  A[i]={read(),read(),l[i],r[i],i};
	sort(A+1,A+n+1);
	cdq(1,n);
	for(int i=1;i<=n;i++){
		if(!ans[i])
		  continue;
		write(ans[i]);
		putchar('\n');
	}
	return 0;
}
```
