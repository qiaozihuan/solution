由于每次必须将边权减少正整数，所以边权为 $ 0 $ 就不能继续操作了，我们可以先考虑序列中存在 $ 0 $ 的情况。

我们考虑减少边权的策略，首先，如果一个人将一条边减为 $ 0 $ ，那么接下来两个人都不能再往回走了，情况变成了一条链。

进一步地，我们发现接下来每个人都必须将走过的边权减为 $ 0 $ ，否则下一个人可以直接往回走并把边权减为 $ 0 $ ，结束游戏。

也就是说，当一条边的边权被减为 $ 0 $ 之后，接下来的胜负关系就可根据边数的奇偶性确定了。

对于每个点，我们可以从顺时针和逆时针方向分别找到最近的 $ 0 $ ，如果该点到其中一侧的 $ 0 $ 中间有奇数条边权 $ >0 $ 的边，则先手必胜。

如果两侧都是偶数条边呢？此时先手无论往哪个方向，无论是否将第一条边减为 $ 0 $ ，都能使后者达成上文的必胜态，即先手必败。

如何快速计算合法的点数呢？我们考虑相邻的两个 $ 0 $ ，设其中间有 $ len $ 条边权为正数的边。如果 $ len $ 为奇数，那么中间的每个点都是合法的，否则只有一半是合法的。这个贡献可以通过线段树维护，单点修改也是容易维护的。

接下来考虑序列中不存在 $ 0 $ 的情况。首先，当环长度为奇数时，无论从哪个点出发都是先手必胜，先手只需将任意一条相邻边权减为 $ 0 $ ，然后沿环走一圈即可。

对于环为偶数的情况，第一个将任意一条边权减为 $ 0 $ 的人就输了，可以认为此时将限制改为了边权不允许被减少到 $ <1 $ ，相当于在原限制条件下将所有边权 $ -1 $ 。也就是说，在这种情况下，将所有边权 $ -1 $ ，不影响答案。

所以我们只需将序列的全部边权不断 $ -1 $ ，直到序列中出现 $ 0 $ ，然后套用序列中存在 $ 0 $ 时的做法，换言之，我们相当于将区间最小值视为 $ 0 $ 。只需用线段树维护区间最小值及被分出的若干段序列贡献之和即可。

```cpp
#include<cstdio>
#include<algorithm>
#include<cstring>
int read(){
	int x=0,f=1;
	char ac=getchar();
	while(ac<'0'||ac>'9'){
		if(ac=='-') f=-1;
		ac=getchar();
	}
	while(ac>='0'&&ac<='9'){
		x=(x<<3)+(x<<1)+(ac-'0');
		ac=getchar();
	}
	return x*f;
} 
int n,q,a[300005];
struct node{
	int minx,lx,rx,ans;
}w[1200005];
node pushup(node a,node b){
	node c;
	if(a.minx<b.minx) c=a;
	else if(b.minx<a.minx) c=b;
	else{
		c.minx=a.minx;
		c.ans=a.ans+b.ans;
		int len=b.lx-a.rx-1;
		if(len&1) c.ans+=len+1;
		else c.ans+=len/2;
		c.lx=a.lx,c.rx=b.rx;
	}
	return c;
}
void build(int u,int l,int r){
	if(l==r){
		w[u].lx=w[u].rx=l;
		w[u].ans=0;
		w[u].minx=a[l];
		return;
	}
	int mid=l+r>>1;
	build(u<<1,l,mid),build(u<<1|1,mid+1,r);
	w[u]=pushup(w[u<<1],w[u<<1|1]);
}
void update(int u,int l,int r,int p,int x){
	if(l==r){
		w[u].minx=x;
		return;
	}
	int mid=l+r>>1;
	if(p<=mid) update(u<<1,l,mid,p,x);
	else update(u<<1|1,mid+1,r,p,x);
	w[u]=pushup(w[u<<1],w[u<<1|1]);
}
node query(int u,int L,int R,int l,int r){
	if(L>=l&&R<=r) return w[u];
	int mid=L+R>>1;
	if(r<=mid) return query(u<<1,L,mid,l,r);
	if(l>mid) return query(u<<1|1,mid+1,R,l,r);
	return pushup(query(u<<1,L,mid,l,r),query(u<<1|1,mid+1,R,l,r));
}
int main(){
//	freopen("ring2.in","r",stdin);
//	freopen("ring.out","w",stdout);
	n=read(),q=read();
	for(int i=1;i<=n;i++) a[i]=read();
	build(1,1,n);
	while(q--){
		int opt=read();
		if(opt==1){
			int p=read(),x=read();
			update(1,1,n,p,x);
		}
		else{
			int l=read(),r=read();
			node now=query(1,1,n,l,r);
			if(now.minx==0){
				int ans=now.ans,len=r-now.rx+now.lx-l;
				if(len&1) ans+=len+1;
				else ans+=len/2;
				printf("%d\n",ans);
			}
			else{
				if((r-l+1)&1) printf("%d\n",r-l+1);
				else{
					int ans=now.ans,len=r-now.rx+now.lx-l;
					if(len&1) ans+=len+1;
					else ans+=len/2;
					printf("%d\n",ans);
				}
			}
		}
	}
	return 0;
}
```
