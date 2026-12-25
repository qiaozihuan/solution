基础的思路出题人已经说的很清楚了。就是考虑扫描线，动态维护每条直线当前排名。一共只有 $O(n^2)$ 个交点，每次遇到交点就修改排名。

但是这题主要难点在于有多条线相交于一点怎么处理。出题人给出了一种将一个排名 $+1$ 一个排名 $-1$ 的方法，挺妙的。

但是你发现每次排名变动的是一个区间 $[L,R]$ 且 $\sum (R-L+1)=O(n^2)$，所以直接取出来暴力排序就行。时间复杂度 $O(n^2\log n)$。

code：

```cpp
int n,m,k,s,p[M],rk[M];
ll ans[N];pair<ll,int> b[M];
struct Line{
	int k,b;
}l[M];
struct node{
	int x,u,v;
}a[N<<2];
il bool cmp(node x,node y){
	return x.x!=y.x?x.x<y.x:x.v<y.v;
}
void Yorushika(){
	scanf("%d%d%d",&n,&m,&k);
	rep(i,1,n){
		scanf("%d%d",&l[i].k,&l[i].b);
	}
	rep(i,1,n){
		rep(j,i+1,n){
			if(l[i].k==l[j].k){
				continue;
			}
			int x=floor(1.*(l[j].b-l[i].b)/(l[i].k-l[j].k));
			ll u=1ll*l[i].k*(x-1)+l[i].b,v=1ll*l[j].k*(x-1)+l[j].b;
			if(u>v){
				a[++s]={x,i,j};
			}else{
				a[++s]={x,j,i};
			}
		}
	}
	rep(i,1,m){
		int x;scanf("%d",&x);
		a[++s]={x,i,0};
	}
	sort(a+1,a+s+1,cmp);
	rep(i,1,n){
		b[i]=Mp(l[i].k*-(1ll<<31)+l[i].b,i);
	}
	sort(b+1,b+n+1);
	rep(i,1,n){
		p[b[i].se]=i,rk[i]=b[i].se;
	}
	rep(i,1,s){
		int j=i,L=inf,R=-inf;
		while(a[j].x==a[i].x){
			if(!a[j].v){
				ans[a[j].u]=1ll*l[rk[k]].k*a[j].x+l[rk[k]].b;
			}else{
				int x=a[j].u,y=a[j].v;
				L=min({L,p[x],p[y]}),R=max({R,p[x],p[y]});
			}
			j++;
		}
		if(L<1e9){
			rep(j,L,R){
				 b[j]=Mp(1ll*l[rk[j]].k*(a[i].x+1)+l[rk[j]].b,rk[j]);
			}
			sort(b+L,b+R+1);
			rep(j,L,R){
				p[b[j].se]=j,rk[j]=b[j].se;
			}
		}
		i=j-1;
	}
	rep(i,1,m){
		printf("%lld\n",ans[i]);
	}
}
signed main(){
	int t=1;
	//	scanf("%d",&t);
	while(t--)
		Yorushika();
}
```
