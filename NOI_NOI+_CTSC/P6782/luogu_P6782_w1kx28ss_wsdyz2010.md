我们令 $f(x,l,r)$ 为 $x$ 的子树中编号在 $[l,r]$ 中的数的个数，则有一个比较明显的容斥：一个询问的答案为
$$
\frac{f(x,l,r)\times (f(x,l,r)-1)-\sum_{y\in son(x)}f(y,l,r)\times (f(y,l,r)-1)}{2}
$$
我们考虑对节点度数进行根号分治。

我们令 $deg_x$ 为 $x$ 的度数。若 $deg_x\leq \sqrt n$，由于 $x$ 的子树在 dfs 序上是连续的，所以问题转化为一个二维数点问题。于是我们可以把所有询问都存下来，由于这里有 $O(n\sqrt n)$ 个询问和 $O(n)$ 次修改，所以我们用值域分块来处理。但是这里空间就成了 $O(n\sqrt n)$ 的。不过我们发现，一个节点所有的儿子的子树在 dfs 序上代表的区间一定是连续且不交的。所以可以只存询问的节点。

具体来说，我们先给 $deg_x\leq \sqrt n$ 的节点的所有儿子打上标记，然后按照 dfs 序扫一遍树上的点，若该节点有标记，则我们扫一遍它的父亲的所有询问，将每个询问的答案都减去 $\frac{f(y,l,r)\times (f(y,l,r)-1)}{2}$。我们用个值域分块来平衡一下复杂度就能做到 $O(n\sqrt n)$ 了。

若 $deg_x > \sqrt n$，我们将它的前 $\sqrt n$ 个重儿子拉出来进行二维数点，操作和上面一样。然后我们把剩下的每个儿子的子树的点离散化下来到序列上，再把每棵子树染成一种颜色，然后用莫队跑个数颜色便可。由于我们将前 $\sqrt n$ 个重儿子拉了出来，所以剩下的每个点的度数肯定都小于等于 $\sqrt n$。也就是说，每个点最多被一个点所涉及，从而跑一遍莫队。所以莫队涉及的的点的总数是 $O(n)$ 的，所以这里的复杂度为 $O(n\sqrt n)$。

---

由于个人感觉二维数点部分很好懂，所以这里就放个莫队代码。若有要完整代码或有疑问可私。
```cpp
void dfs1(int x, int fa){
	b[++num]=x;
	for(int i=0;i<g[x].size();++i){
		if(g[x][i]==fa)continue;
		dfs1(g[x][i],x);
	}
}
void dfs2(int x,int fa,int v){
	a[d[x]]=v;
	for(int i=0;i<g[x].size();++i){
		if(g[x][i]==fa)continue;
		dfs2(g[x][i],x,v);
	}
}
void modui(int x,int y){
	long long sum=0;
	for(int i=q2[x].l;i<=q2[x].r;++i){
		sum-=1ll*tot[a[i]]*(tot[a[i]]-1)/2;
		tot[a[i]]++;
		sum+=1ll*tot[a[i]]*(tot[a[i]]-1)/2;
	}
	ans[q2[x].id]-=sum;
	for(int i=x+1;i<=y;++i){
		if(q2[i].l<q2[i-1].l){
			for(int j=q2[i-1].l-1;j>=q2[i].l;--j){
				sum-=1ll*tot[a[j]]*(tot[a[j]]-1)/2;
				tot[a[j]]++;
				sum+=1ll*tot[a[j]]*(tot[a[j]]-1)/2;
			}
		}
		if(q2[i].r>q2[i-1].r){
			for(int j=q2[i-1].r+1;j<=q2[i].r;++j){
				sum-=1ll*tot[a[j]]*(tot[a[j]]-1)/2;
				tot[a[j]]++;
				sum+=1ll*tot[a[j]]*(tot[a[j]]-1)/2;
			}
		}
		if(q2[i].l>q2[i-1].l){
			for(int j=q2[i-1].l;j<=q2[i].l-1;++j){
				sum-=1ll*tot[a[j]]*(tot[a[j]]-1)/2;
				tot[a[j]]--;
				sum+=1ll*tot[a[j]]*(tot[a[j]]-1)/2;
			}
		}
		if(q2[i].r<q2[i-1].r){
			for(int j=q2[i-1].r;j>=q2[i].r+1;--j){
				sum-=1ll*tot[a[j]]*(tot[a[j]]-1)/2;
				tot[a[j]]--;
				sum+=1ll*tot[a[j]]*(tot[a[j]]-1)/2;
			}
		}
		ans[q2[i].id]-=sum;
	}
}




  for(int i=1;i<=n;++i){
		if(!q1[i].size()||deg[i]<=limits)continue;
		num=0;
		for(int j=0;j<g[i].size();++j){
			if(g[i][j]==f[i]||vis[g[i][j]])continue;
			dfs1(g[i][j],i);
		}
		if(!num)continue;
		sort(b+1,b+num+1);
		for(int j=1;j<=num;++j)d[b[j]]=j;
		for(int j=0;j<g[i].size();++j){
			if(g[i][j]==f[i]||vis[g[i][j]])continue;
			dfs2(g[i][j],i,g[i][j]);
		}
		int res=0;
		for(int j=0;j<q1[i].size();++j){
			int l1=1,r1=num,mid,x,y;
			while(l1<=r1){
				mid=(l1+r1)>>1;
				if(b[mid]<q1[i][j].l)l1=mid+1;
				else r1=mid-1;
			}
			x=l1;
			l1=1,r1=num;
			while(l1<=r1){
				mid=(l1+r1)>>1;
				if(b[mid]<=q1[i][j].r)l1=mid+1;
				else r1=mid-1;
			}
			y=l1-1;
			if(x<=y)q2[++res]={x,y,q1[i][j].id};
		}
		if(!res)continue;
		sizb=sqrt(num);
		sort(q2+1,q2+res+1);
		modui(1,res);
		memset(tot,0,sizeof(tot));
	}
```
