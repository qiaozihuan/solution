观察数据范围，发现 $n\le 10^6$，$k \le 10^5$，感觉朴素 01 背包非常不可做啊。

然后你意识到重量（尺寸）很小。那要怎么样利用这个东西呢？

容易想到可以把所有物品按照重量分组。选择一个重量为 $s$ 的物品时，一定是从这一组中选择没有被选的价值最高的那个。设 $v_{s,k}$ 表示重量为 $s$ 的组中价值第 $k$ 大的。

那么 dp 状态就很好想了。定义 $f_{i,j}$ 表示考虑重量为 $1$ 到 $i$ 的物品，背包占用总重量为 $j$ 的最大价值。转移方程是显然的：

$$f_{i,j}\leftarrow\max_k \big(f_{i-1,j-ik}+\sum_{r=1}^{k} v_{i,r}\big)$$

考虑优化。

注意到第二维的转移 $j-ik$ 步长是固定的，所以可以按照模 $i$ 的余数 $p$ 分成 $i$ 组。

然后就可以得到：

$$f_{i,\, ij + p} \leftarrow \max_{\max(0,\, j - cnt_i) \le k \le j} \big( f_{i-1,\, ik + p} + \sum_{r=1}^{j-k} v_{i,r} \big)$$

对 $v_{i,r}$ 做个前缀和，然后你就发现你可以做决策单调性优化 dp 了！

时间复杂度 $O\big(\sum_{i=1}^{\max(s)} k \log(\frac{k}{i})\big)$。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(a,b,c) for(int a=(int)b;a<=(int)(c);a++)
#define pb push_back
#define int long long
using namespace std;
constexpr int N=1e5+5,MOD=998244353;
int n,k,f[N],g[N],h[N];
vector<int> val[305];
void dnc(int l,int r,int optl,int optr,int w){
	if(l>r) return;
	int mid=l+r>>1,opt=optl,best=-1;
	For(i,optl,min(mid,optr)){
		if(mid-i>=(int)val[w].size()) continue;
		if(g[i]+val[w][mid-i]>best)
			best=g[i]+val[w][mid-i],opt=i;
	}
	h[mid]=best;
	dnc(l,mid-1,optl,opt,w);
	dnc(mid+1,r,opt,optr,w);
}
signed main(){
	cin>>n>>k;
	For(i,1,n){
		int s,v;
		cin>>s>>v;
		val[s].pb(v);
	}
	For(i,1,300){
		if(val[i].empty()) continue;
		sort(val[i].rbegin(),val[i].rend());
		val[i].insert(val[i].begin(),0);
		For(j,1,(int)val[i].size()-1)
			val[i][j]+=val[i][j-1];
		For(r,0,i-1){
			int sz=(k-r)/i;
			if(sz<0) continue;
			For(j,0,sz)
				g[j]=f[j*i+r];
			dnc(0,sz,0,sz,i);
			For(j,0,sz)
				f[j*i+r]=h[j];
		}
	}
	For(i,1,k){
		f[i]=max(f[i],f[i-1]);
		cout<<f[i]<<" \n"[i==k];
	}
	return 0;
}
```
:::
使用 Gemini 查错。
