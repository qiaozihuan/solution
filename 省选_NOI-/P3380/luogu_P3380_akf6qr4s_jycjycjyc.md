复杂度劣完了，不会基数排序导致的。

此篇题解是 $O(m\sqrt n \log n)$的。

其实可以把 $\log$ 平衡进根号，不过我不管了。

我们考虑分块过掉这个题。

:::info[约定一些符号]
设原序列为 $a$。  
设 $\text{block}$ 表示一个下标块的长度。  
设 $\text{block\_val}$ 表示一个值域块的长度。  
设下标块总数为 $\text{tot}$。  
设值域块总数为 $\text{tot\_val}$。  
对于一个数 $x$，称 $x$ 所在的下标块为 $\text{belong}_x$。  
对于一个数 $x$，称 $x$ 所在的值域块为 $\text{belong\_val}_x$。  
设第 $i$ 个下标块的左，右端点分别为 $\text{L}_i,\text{R}_i$。  
设第 $i$ 个值域块的左，右端点分别为 $\text{L}\_\text{val}_i,\text{R}\_\text{val}_i$。  
设 $f_{i,j}$ 表示前 $i$ 个下标块中，落在第 $j$ 个值域块的数的个数。  
设 $g_{i,j}$ 表示前 $i$ 个下标块中，值为 $j$ 的数的个数。
:::
## 操作 1：rnk
实际就是计算有多少个数比 $k$ 小。

若 $[l,r]$ 在同一下标块，直接扫就好了。

若 $[l,r]$ 不在同一下标块，我们考虑分成两个部分：中间的整块和两边的散块。

两边的散块直接扫就好了。

对于中间的整块，我们考虑一个一个值域块加，然后加上剩下的。

具体地，我们这部分要计算的值就是：
$$
\sum_{i=l}^{\text{R}_{\text{belong}_l}} [a_i<k]+\sum_{i=\text{L}_{\text{belong}_r}}^r [a_i<k]+\sum_{i=1}^{\text{belong\_val}_{k-1}-1} (f_{\text{belong}_r-1,i}-f_{\text{belong}_l,i})+\sum_{i=\text{L\_val}_{\text{belong\_val}_{k-1}}}^{k-1} (g_{\text{belong}_r-1,i}-g_{\text{belong}_l,i})
$$

注意，我们在输出的时候需要加一，但是在函数中没有加一。因为如果加一，在 suf 操作时会有一些问题。
## 操作 2：kth
不会。

若左右端点同下标块，则复制查询区间，排序后返回第 $k$ 个值。快选也可以。

我们考虑处理不同块的情况。

我们先复制左右散块，将复制出来的数组升序排序。

然后我们逐个枚举值域块，在枚举的同时合并计数。

若我计数了第 $i$ 个值域块后，所计算的数仍不到 $k$ 个，则继续整块计数。

否则，撤销此次对第 $i$ 个值域块的计数，开始逐个枚举这个值域块内的值，对值计数。若枚举到某个值后，所计数的值超过了 $k$，那么就是这个数。

在枚举中间整块的值域的同时对已排序的左右散块维护一个指针。

具体看代码吧。

## 操作 3：change
考虑将第 $pos$ 个数改为 $x$。我们实际上是对 $i \in [\text{belong}_{pos},\text{tot}]$ 这些下标块的 $f_{i,\text{belong\_val}_{a_{pos}}},g_{i,a_{pos}}$ 和 $f_{i,\text{belong\_val}_x},g_{i,x}$ 进行更改。分别是减一和加一。

具体也看代码。

## 操作 4,5：pre,suf
像平衡树一样，这两个操作可以通过 rnk 和 kth 来组合得出。

pre：设 $id$ 表示 $\text{rnk}(x)+1$。若 $id$ 为 $1$，则操作非法。否则输出 $\text{kth}(id-1)$。

suf：设 $id$ 表示 $\text{rnk}(x+1)$。若 $id$ 为 $r-l+1$，则操作非法，否则输出 $\text{kth}(id+1)$。

解释一下为什么不能直接将 ``rnk`` 的返回值在函数内就加一。若直接在函数内的 ``return`` 处加一，则后继的 $id$ 会产生一些问题：我们计算的是 $x$ 在区间内的排名，但我们并不知道 $x$ 是否在区间内。而后继所需要计算的是小于等于 $x$ 的数的个数，并不能直接令 $id=\text{rnk}(x+1)-1$，因为你不知道这个减一是否是对的。

:::info[code]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
static constexpr int N = 2e5+1,V = N<<1,B = sqrt(N)+3,B_val = sqrt(V)+3;
int n,m,a[N],len = 0,lsh[N<<1];
struct node{
	int opt,l,r,pos,k;
}que[N];
static int block,tot,L[B],R[B],belong[N];
int f[B][B_val],g[B][V];
static int block_val,tot_val,L_val[B_val],R_val[B_val],belong_val[V];
int tmp[B<<1];
void build(){
	block = sqrt(n);
	tot = (n+block-1)/block;
	for(int i = 1;i<=n;++i){
		belong[i] = (i-1)/block+1;
	}
	for(int i = 1;i<=tot;++i){
		L[i] = (i-1)*block+1;
		R[i] = min(n,i*block);
	}
	block_val = sqrt(len);
	tot_val = (len+block_val-1)/block_val;
	for(int i = 1;i<=len;++i){
		belong_val[i] = (i-1)/block_val+1;
	}
	for(int i = 1;i<=tot_val;++i){
		L_val[i] = (i-1)*block_val+1;
		R_val[i] = min(len,i*block_val);
	}
	for(int i = 1;i<=n;++i){
		++f[belong[i]][belong_val[a[i]]];
		++g[belong[i]][a[i]];
	}
	for(int i = 1;i<=tot;++i){
		for(int j = 1;j<=tot_val;++j){
			f[i][j]+=f[i-1][j];
		}
		for(int j = 1;j<=len;++j){
			g[i][j]+=g[i-1][j];
		}
	}
}
inline int rnk(const int &l,const int &r,const int &k){
	if(k == 1){
		return 0;
	}
	if(belong[l] == belong[r]){
		int cnt = 0;
		for(int i = l;i<=r;++i){
			if(a[i]<k){
				++cnt;
			}
		}
		return cnt;
	}
	int cnt = 0;
	for(int i = l;i<=R[belong[l]];++i){
		if(a[i]<k){
			++cnt;
		}
	}
	for(int i = L[belong[r]];i<=r;++i){
		if(a[i]<k){
			++cnt;
		}
	}
	int id = belong_val[k-1]-1;
	for(int i = 1;i<=id;++i){
		cnt+=f[belong[r]-1][i]-f[belong[l]][i];
	}
	for(int i = L_val[id+1];i<k;++i){
		cnt+=g[belong[r]-1][i]-g[belong[l]][i];
	}
	return cnt;
}
inline int kth(const int &l,const int &r,const int &k){
	if(belong[l] == belong[r]){
		int cnt = 0;
		for(int i = l;i<=r;++i){
			tmp[++cnt] = a[i];
		}
		stable_sort(tmp+1,tmp+cnt+1);
		return lsh[tmp[k]];
	}
	int cnt = 0;
	for(int i = l;i<=R[belong[l]];++i){
		tmp[++cnt] = a[i];
	}
	for(int i = L[belong[r]];i<=r;++i){
		tmp[++cnt] = a[i];
	}
	stable_sort(tmp+1,tmp+cnt+1);
	int pos = 0,lst = 0,now = 0;
	for(int i = 1;i<=tot_val;++i){
		now+=f[belong[r]-1][i]-f[belong[l]][i];
		lst = pos;
		while(pos<cnt&&tmp[pos+1]<=R_val[i]){
			++pos;
		}
		if(now+pos<k){
			continue;
		}
		pos = lst;
		now-=f[belong[r]-1][i]-f[belong[l]][i];
		for(int j = L_val[i];j<=R_val[i];++j){
			now+=g[belong[r]-1][j]-g[belong[l]][j];
			while(pos<cnt&&tmp[pos+1]<=j){
				++pos;
				if(now+pos>=k){
					return lsh[j];
				}
			}
			if(now+pos>=k){
				return lsh[j];
			}
		}
	}
}
inline void change(const int &pos,const int &x){
	for(int i = belong[pos];i<=tot;++i){
		--f[i][belong_val[a[pos]]];
		--g[i][a[pos]];
	}
	a[pos] = x;
	for(int i = belong[pos];i<=tot;++i){
		++f[i][belong_val[a[pos]]];
		++g[i][a[pos]];
	}
}
inline int pre(const int &l,const int &r,const int &k){
	int id = rnk(l,r,k)+1;
	if(id == 1){
		return -2147483647;
	}
	return kth(l,r,id-1);
}
inline int suf(const int &l,const int &r,const int &k){
	int id = rnk(l,r,k+1);
	if(id == r-l+1){
		return 2147483647;
	}
	return kth(l,r,id+1);
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin >> n >> m;
	for(int i = 1;i<=n;++i){
		cin >> a[i];
		lsh[++len] = a[i];
	}
	for(int i = 1;i<=m;++i){
		cin >> que[i].opt;
		if(que[i].opt == 1){
			cin >> que[i].l >> que[i].r >> que[i].k;
		}else if(que[i].opt == 2){
			cin >> que[i].l >> que[i].r >> que[i].k;
		}else if(que[i].opt == 3){
			cin >> que[i].pos >> que[i].k;
		}else if(que[i].opt == 4||que[i].opt == 5){
			cin >> que[i].l >> que[i].r >> que[i].k;
		}
		if(que[i].opt!=2){
			lsh[++len] = que[i].k;
		}
	}
	stable_sort(lsh+1,lsh+len+1);
	len = unique(lsh+1,lsh+len+1)-lsh-1;
	for(int i = 1;i<=n;++i){
		a[i] = lower_bound(lsh+1,lsh+len+1,a[i])-lsh;
	}
	build();
	for(int i = 1;i<=m;++i){
		if(que[i].opt!=2){
			que[i].k = lower_bound(lsh+1,lsh+len+1,que[i].k)-lsh;
		}
		if(que[i].opt == 1){
			cout << rnk(que[i].l,que[i].r,que[i].k)+1 << '\n';
		}else if(que[i].opt == 2){
			cout << kth(que[i].l,que[i].r,que[i].k) << '\n';
		}else if(que[i].opt == 3){
			change(que[i].pos,que[i].k);
		}else if(que[i].opt == 4){
			cout << pre(que[i].l,que[i].r,que[i].k) << '\n';
		}else{
			cout << suf(que[i].l,que[i].r,que[i].k) << '\n';
		}
	}
	return 0;
}
```
:::
