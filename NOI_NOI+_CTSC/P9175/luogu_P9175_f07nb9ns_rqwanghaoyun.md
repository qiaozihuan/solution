题目给出一棵节点数为 $n$ 的树，边 $i$ 的边权可以使用 $c_i$ 的代价变为 $s_i$ ，给出 $q$ 个询问，问 $a \rightarrow b$ 的路径中使用 $\le e$ 的代价能使路径上的边权最小值最大为多少


可以用 要求 $a \rightarrow b$ 路径上的最小值最大，所以考虑二分。

$\operatorname{check(mid)}$ 时，如果路径上有 $v_i$ 小于 $mid$，则要花费 $c_i$，就能发现相当于是查 $a \rightarrow b$ 路径上原边权在 $1 \rightarrow mid$ 间的边 $c_i$ 的和，容易想到线段树。

于是考虑维护可持久化线段树，其中线段树的下标代表原边权 $v_i$，$sum$ 则记录 ${c_i}$ 。每个节点的线段树由父亲的线段树转变而来，所以 $sum_{rt_i}$ 记录的边是根节点到 $i$ 的路径上的所有边的 $\sum c_i$。

所以想要求 $a \rightarrow lca$ 的边的 $\sum$ 就可以用 $sum_a -sum_{lca}$ 计算。同理 $a \rightarrow b$ 的路径和就是 $sum_a + sum_b -2 \times sum_{lca}$。

因此在二分时考虑 $\operatorname{check(p)}:$ 
```cpp
ask(rt_a,1,Max,p-1)+ask(rt_b,1,Max,p-1)-2\times ask(rt_{lca},1,Max,p-1) <= e
```

时间复杂度 $O(q*\log^2n)$，但可以使用线段树上二分优化掉一个 $\log(n)$ 

### 注意事项
二分查询时是 $p-1$，因为只需要没有小于 $p$ 的就行了，如果等于则不需要花钱变大


二分的范围 $l$ ~ $r$ 的 $l$ 初始为 $1$，$r$ 的初始值为 $a$ ~ $b$ 的路径上 $\min(s_i)$ ，这是防止无解判成 $true$，可以使用倍增在计算 $lca$ 时时记录

$rt_0=1$

# AC CODE
```cpp
 #include<iostream>
using namespace std;
long long n;
long long cnt,rr[200006],ne[200006],h[100006],lx[200006],lmx[200006],cx[200006];
long long dy[200006];
long long l[10000006],r[10000006],sum[10000006];
long long rt[100006];
long long t;
void jl(long long p1,long long a,long long b,long long d,long long x){
	t++;
	long long p=t;
	sum[p]=sum[p1]+d;
	if(a==b){
		return ;
	}
	long long g=(a+b)>>1;
	if(g>=x){
		r[p]=r[p1];
		l[p]=t+1;
		jl(l[p1],a,g,d,x);
	}else{
		l[p]=l[p1];
		r[p]=t+1;
		jl(r[p1],g+1,b,d,x);
	}
	return ;
}
long long ask(long long p,long long a,long long b,long long y){
	if(b<=y){
		return sum[p];
	}
	long long g=(a+b)>>1,ans=0;
	ans+=ask(l[p],a,g,y);
	if(g<y)ans+=ask(r[p],g+1,b,y);
	return ans;
}
long long f[100006][36],px[100006][36];
long long dep[100006];
void dfs(long long p,long long fa,long long fr){
	dep[p]=dep[fa]+1;
	f[p][0]=fa;
	px[p][0]=lmx[fr];
	for(int i=1;i<26;i++){
		f[p][i]=f[f[p][i-1]][i-1];
		px[p][i]=min(px[f[p][i-1]][i-1],px[p][i-1]);
		if(!f[p][i])break;
	}
	rt[p]=t+1;
	jl(rt[fa],1,1000000000,cx[fr],lx[fr]);
	for(int i=h[p];i;i=ne[i]){
		long long v=rr[i];
		if(v==fa)continue;
		dfs(v,p,i);
	}
	return ;
}
long long lca1(long long x,long long y){
	if(dep[x]<dep[y])swap(x,y);
	for(int i=21;i>=0;i--){
		if(dep[f[x][i]]>=dep[y]){
			x=f[x][i];
		}
	}
	if(x!=y){
		for(int i=21;i>=0;i--){
			if(f[x][i]!=f[y][i]){
				x=f[x][i],y=f[y][i];
			}
		}
		return f[x][0];
	}
	return x;
}
long long lca2(long long x,long long y){
	if(dep[x]<dep[y])swap(x,y);
	long long ans=1e18;
	for(int i=21;i>=0;i--){
		if(dep[f[x][i]]>=dep[y]){
			ans=min(ans,px[x][i]);
			x=f[x][i];
		}
	}
	if(x!=y){
		for(int i=21;i>=0;i--){
			if(f[x][i]!=f[y][i]){
				ans=min(ans,px[x][i]);
				ans=min(ans,px[y][i]);
				x=f[x][i],y=f[y][i];
			}
		}
		ans=min(px[x][0],ans);
		ans=min(px[y][0],ans);
		return ans;
	}
	return ans;
}
long long check(long long p,long long u,long long v,long long lca){ 
	return ask(rt[u],1,1000000000,p)+ask(rt[v],1,1000000000,p)-2*ask(rt[lca],1,1000000000,p);
}
int main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	scanf("%lld",&n);
	for(int i=1;i<n;i++){
		long long x,y,v,c,s;
		scanf("%lld%lld%lld%lld%lld",&x,&y,&v,&c,&s);
		cnt++;
		rr[cnt]=y,ne[cnt]=h[x],h[x]=cnt;
		lx[cnt]=v,lmx[cnt]=s,cx[cnt]=c;
		cnt++;
		rr[cnt]=x,ne[cnt]=h[y],h[y]=cnt;
		lx[cnt]=v,lmx[cnt]=s,cx[cnt]=c;
	}
	rt[0]=1;
	dfs(1,0,0);
	long long q;
	scanf("%lld",&q);
	while(q--){
		long long a,b,e;
		scanf("%lld%lld%lld",&a,&b,&e);
		long long L=lca1(a,b);
		long long l=1,r=lca2(a,b);
		while(l<r){
			long long mid=(l+r+1)>>1;
			if(check(mid-1,a,b,L)<=e){
				l=mid;
			}else{
				r=mid-1;
			}
		}
		printf("%lld\n",l);
	}
	return 0;
}

```
