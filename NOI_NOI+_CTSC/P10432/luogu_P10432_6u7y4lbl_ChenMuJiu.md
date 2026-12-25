感觉自己赛时的时候有点智。  
首先，我们发现酒店会建在严格最小值处，并且整个数组只能有一个严格最小值。  
建完酒店之后，我们按照高度 $h$ 从小到大处理，假设已经完成构建操作的点中，$c_i$ 的最小值为 $cost$（特别的，酒店视为完成构筑操作的节点），则对于高度 $h$ 的节点，有以下三种选择：  

1. 和前面一个本来就有的连接设施无代价连接
2. 使用 $cost$ 的代价在前面创造一个连接设施
3. 使用 $k$ 的代价将高度拔高 $1$。

很容易想到，如果可以和前面无代价连接，我们会尽可能地和前面链接，否则留到后面，节省的代价只会更少。  
这样可以写出一个四维的 dp，定义 $f_{h,up,c,cost}$ 表示现在处理到高度 $h$，有 $up$ 个高度小于 $h$ 的点被传上来了，且前面还有 $c$ 个连接设施可以无代价连接，已经处理过的节点中，$c_i$ 的最小值为 $cost$。  
令高度恰为 $h$ 的点有 $x$ 个，这些节点中，$c_i$ 的最小值为 $mi_h$，则转移如下：  

1. $f_{h+1,0,c,\min(cost,mi_h)}\leftarrow f_{h,up,c,cost}\ (c\ge x+up)$
2. $f_{h+1,j,x+up-j,\min(mi_h,cost)}\leftarrow f_{h,up,c,cost}+jk+(x+up-j-c)cost\ (x+up-j>0)$

3. $f_{h+1,j,x+up-j,cost}\leftarrow f_{h,up,c,cost}+jk+(x+up-j-c)cost\ (x+up-j=0)$

容易做到一个 $O(Hn^4)$ 的转移。  
考虑优化，我们发现，$j\le x+up-c$，因此 $x+up-j=0$ 只有当 $c=0$ 的时候才会触发，然而，初始状态中，存在一个可用的无代价连接设施，也就是酒店对应的，因此 $c$ 始终不等于 $0$，所以 $j<x+up$，因此 $x+up-j>0$，也就是说，第三条转移式其实是没有一点用的，因此，$cost$ 就等于 $\min_{x=1}^h mi_x$，这样就消掉了一维，做到了 $O(Hn^3)$。  
更进一步，发现转移瓶颈在第二条转移，观察第二条转移：$f_{h+1,j,x+up-j}\leftarrow f_{h,up,c}+jk+(x+up-j-c)cost$，若我们将可以转移到某一个状态的 $val_{a^\prime,b^\prime}=\min f_{h,up,c}-c\times cost$，则 $up,c$ 满足 $up+x=a^\prime+b^\prime$ 且 $a\prime \le x+up-c$，且 $f_{h+1,a^\prime,b^\prime}=val_{a^\prime,b^\prime}+a^\prime k+b^\prime cost$，显然我们先将 $val_{x+up,x+up-c}\leftarrow f_{h,up,c}-c\times cost$，最后做一遍前缀最小值即可得到正确的 $val$ 数组，单次转移就优化到了 $O(Hn^2)$。  
显然在最优方案中，有用的高度并不是整个值域的，我们只需要让所有的位置高度不同即可，也就是让所有点平铺开，这样有效的高度其实只有 $O(n)$ 个，时间复杂度就是 $O(n^3)$ 的。  
最后，显然存在一个答案不超过 $6\times 10^{11}$ 的答案，而 $Hnk$ 可能会爆掉 long long，对 $10^{18}$ 取 $\min$ 即可。  

```c++
int tot;
int tmp[305];
 
int f[2][305][305],g[305][305];
int cnt[305],mi[305];
void solve(){
	for(int i=1;i<=n;i++)
		tmp[++tot]=h[i];
	sort(tmp+1,tmp+tot+1);
	for(int i=2;i<=tot;i++)
		tomax(tmp[i],tmp[i-1]+1);
	tot++;
	tmp[tot]=tmp[tot-1]+1;
	
	memset(mi,0x3f,sizeof(mi));
	for(int i=1,pos;i<=n;i++){
		pos=lower_bound(tmp+1,tmp+tot+1,h[i])-tmp;
		
		cnt[pos]++;
		tomin(mi[pos],c[i]);
	}
	for(int i=2;i<=tot;i++)
		tomin(mi[i],mi[i-1]);
	
	memset(f,0x3f,sizeof(f));
	f[0][cnt[1]-1][1]=(cnt[1]-1)*(tmp[2]-tmp[1])*k;
	for(int h=2;h<tot;h++){
		int x=cnt[h];
		int cost=mi[h-1];
		int delta=tmp[h+1]-tmp[h];
		memset(g,0x3f,sizeof(g));
		for(int i=0;i<=n;i++){
			if(x+i>n)break;
			for(int c=0;c<=n;c++){
				if(c>=x+i)tomin(f[1][0][c],f[0][i][c]); 
				else tomin(g[x+i][c],f[0][i][c]-c*cost);	
			}
		}
		for(int sum=x;sum<=n;sum++){
			for(int w=0;w<=sum;w++){
				int v=min(__int128(1e18),g[sum][w]+w*cost+__int128(sum-w)*k*delta);
				tomin(f[1][sum-w][w],v);
				tomin(g[sum][w+1],g[sum][w]);
			} 
		}
		for(int i=0;i<=n;i++){
			for(int c=0;c<=n;c++){
				f[0][i][c]=f[1][i][c];
				f[1][i][c]=1e18;
			}
		}
	}
	
	int ans=LONG_LONG_MAX;
	for(int c=0;c<=n;c++)
		tomin(ans,f[0][0][c]);
	write(ans),Nxt;
}
```
