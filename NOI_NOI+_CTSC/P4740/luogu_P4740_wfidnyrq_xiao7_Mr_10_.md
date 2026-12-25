# 前言

dp 题单里第一个过的估计也是唯一能过的题，我是嘻嘻象。

图片都是从一个大神的[博客](https://yhx-12243.github.io/OI-transit/records/lg4740%3Bgym101620E.html)里贺的，~~希望他看到了不要辱骂我。~~

情况有点多，忘了变量定义是啥的可以翻一翻前面的内容。

# 正文

首先我们先考虑构造的形式，把节点 $1$ 放在左上角，然后考虑它儿子的放置，此刻发现最多会有两个空位，其他点也是如此，这说明只有**二叉树**有解。

考虑树形 dp，记以 $u$ 为根的子树的答案为 $dp_u$，$son_x$ 表示 $x$ 的儿子个数。

接下来我们考虑分类讨论。

## 情况一

如果 $son_x = 0$，则说明 $x$ 是叶节点，得到 $dp_x=1$。

## 情况二

如果 $son_x = 2$，记 $x$ 的儿子分别为 $y,z$，则有以下两种情况：

![](https://cdn.luogu.com.cn/upload/image_hosting/ewh37xmc.png)

实际上这里是对称的，所以只需要讨论考虑其中一种情况，剩下的反过来即可，这里我们选择图左的情况进行讨论。

1. $son_z=0$，此时 $x$ 所在列被填满了，向前扩展出来的 $y$ 形成了以 $y$ 为根的子问题，贡献为 $f_y$。

2. $son_z=1$，此时我们考虑把 $z$ 的儿子 $w$ 放在 $y$ 前面，和 $y$ 填满一列，如图所示：

![](https://cdn.luogu.com.cn/upload/image_hosting/guf86vij.png)

3. $son_z=2$，此时不可能有解了。


对于此时的情况我们称之为**双端平行**，放到最后设计一个函数 $calc(x,y)$ 进行处理。

## 情况三

如果 $son_x = 1$，说明它的儿子 $y$ 可以放在它的下面的那一行或者后面的一列。

### 分情况一：放在下面

如图所示：

![](https://cdn.luogu.com.cn/upload/image_hosting/b0qh5h82.png)

按照 $y$ 的儿子个数再做讨论。

1. 如果 $son_y = 0$，此时解确定且唯一，贡献为 $1$。

2. 如果 $son_y = 2$，此时显然无解。

3. 如果 $son_y = 1$，这是一个以其儿子 $z$ 为根的子问题，贡献为 $f_z$。

### 分情况二：放在后面

此时又有两种情况，需要考虑 $x$ 下方的位置是否**被占用**。

如果那个点被忽略了，情况如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/hsszclse.png)

此时是一个以 $y$ 为根的子问题，贡献为 $f_y$。

如果那个点被从 $y$ 蛇形延伸的点 $y$ 占用，情况如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/ezurptr7.png)

考虑 $y$ 延伸出去的第一个分界点 $w$，这里，依旧分两种情况讨论（非常的复杂）:

当 $son_w = 1$ 时，则其儿子代表的子树必须是一条长度为**奇数**的链，而 $z$ 就是这条链的终点，此时贡献 $1$。

如图：![](https://cdn.luogu.com.cn/upload/image_hosting/hc2gf9im.png)

当 $son_w = 2$ 时，根据 $w$ 是在第一行还是第二行继续讨论：

情况一:

$w$ 在第一行（此时允许 $w = y$），考虑它的儿子 $g,h$ 的延续方向，此时类似 $son_x = 2$ 的情况也有翻转的两种情况，假设 $h$ 在下方 $g$ 在上方，如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/ri7giin2.png)

在这里 $h$ 会向后延伸一条链，末端为 $z$，需要这条链的长度能刚好放到 $z$ 的位置，否则**下面的讨论无意义**。

- 如果 $son_h = 1$，此时是一个以 $g$ 为根的子问题，贡献为 $f_g$。

- 如果 $son_h = 2$ 则另一个儿子 $β$ 可以继续延伸到下一列和 $g$ 形成**双端平行**的局面，调用 $calc$ 函数解决。

情况二：

$w$ 在第二行（此时需要保证 $y \ne w$），情况如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/ynhbibsy.png)

此时发现是一个以 $g$ 为根的子问题，贡献为 $f_g$。

## 双端平行局面

考虑处理双端平行的局面，现在我们有两个点 $x,y$，考虑它们的分界点 $x^*,y^*$，依旧分类讨论：

### 情况一

这两个点被放在了同一列，此时必须满足 $x^*,y^*$ 都是叶子结点，贡献为 $1$，否则无解。

![](https://cdn.luogu.com.cn/upload/image_hosting/64udnd75.png)

情况如图所示。

#### 情况二

两个点不在同一列，假设 $x^*$ 在 $y^*$ 之前。

![](https://cdn.luogu.com.cn/upload/image_hosting/3crwrhj5.png)

此时我们考虑找到满足 $dis(x,c) = dis(y,y^*)+1$ 的点 $c$，即在第一行 $y^*$ 靠后一列的位置，此时我们发现后续实际上是一个以 $c$ 为根的子问题，贡献为 $f_c$。

# 实现细节

首先分界点的寻找是容易的，它的定义实际上是一颗子树内最浅的有两个儿子的点，如果没有就是链尾。这个直接从子树上延续就可以了，点 $u$ 本身就是分界点就把其设为 $u$。

对于平行情况的情况而，找 $c$ 只需要考虑用 $dfs$ 序映射，因为这是一条链。

时间复杂度 $O(n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=3e5+5,mod=1e9+7;
int n,son[N],cnt,u,v,de[N],pos[N],dfn[N],f[N],ch[N][2],g[N],fa[N];
vector <int> e[N];

// 处理双端平行局面：两个子树 x, y 同时向右生长
int calc(int x,int y){
	int nx = g[x],ny = g[y],dis1=de[nx]-de[x],dis2=de[ny]-de[y];
	// 情况一：分界点在同一列
	if(dis1==dis2){
		if(son[nx] || son[ny])return 0; // 必须都是叶子
		return 1;	
	}
	// 情况二：分界点不在同一列，保证 x 侧更长
	if(dis1<dis2)swap(x,y),swap(nx,ny),swap(dis1,dis2);
	if(!son[ny])return f[dfn[pos[nx]-dis1+dis2+1]]; // y 侧结束，x 侧继续
	return 0;
}

void dfs(int u,int f_){
	pos[u]=++cnt;dfn[cnt]=u;g[u]=u;fa[u]=f_;
	vector<int> tmp;
	for(int i = 0;i < e[u].size();i++){
		int v = e[u][i];
		if(v==f_)continue;
		de[v]=de[u]+1,dfs(v,u),son[u]++;
		tmp.push_back(v);
	}
	// 情况一：叶子节点
	if(!son[u]){
		f[u]=1; 
	}else if(son[u]>2){ // 非二叉树无解
		f[u]=0;
	}else{
		ch[u][0]=tmp[0]; if(son[u]==2) ch[u][1]=tmp[1];
		int ls=ch[u][0],rs=ch[u][1];
		// 情况三：只有一个儿子
		if(son[u]==1){
			// 分情况二：放在后面（不占用下方位置）
			f[u]=(f[u]+f[ls])%mod;
			// 分情况一：放在下面
			if(!son[ls])f[u]=(f[u]+1)%mod;
			else if(son[ls]==1)f[u]=(f[u]+f[ch[ls][0]])%mod;
			// 分情况二：蛇形延伸占用下方位置
			int p = g[ls];
			if(son[p]==0){ // w 是叶子，路径长度需为奇数
				if(p!=ls&&(de[p]-de[u])%2!=0)f[u]=(f[u]+1)%mod;
			}else if(son[p]==2){ // w 是二叉分支点
				int x=ch[p][0],y=ch[p][1];
				for(int i = 0;i <= 1;i++){
					// w 在第一行
					if(son[y]==1){
						int nxt = g[ch[y][0]];
						if(!son[nxt]&&de[p]-de[u]==de[nxt]-de[y])f[u]=(f[u]+f[x])%mod;
					}else if(son[y]==2){
						for(int j = 0;j < 2;j++){
							int now=ch[y][j],nxt = g[now];
							if(!son[nxt]&&de[p]-de[u]==de[nxt]-de[y])f[u]=(f[u]+calc(x,ch[y][1^j]))%mod;
						}
					}
					// w 在第二行
					if(p!=ls){
						int nxt = g[y];
						if(!son[nxt]&&de[nxt]-de[p]==de[p]-de[u]-1)f[u]=(f[u]+f[x])%mod;
					}
					swap(x,y);
				}
			}
			g[u]=g[ls]; // 延续分界点
		}else{
			// 情况二：有两个儿子，进入对称讨论
			for(int i = 0;i < 2;i++){
				if(!son[rs])f[u]=(f[u]+f[ls])%mod; // 一个在下（叶子），一个在右
				else if(son[rs]==1)f[u]=(f[u]+calc(ls,ch[rs][0]))%mod; // 一个在下（链），进入平行
				swap(ls,rs);
			}
		}
	}
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin >> n; 
	for(int i = 1;i < n;i++){
		cin >> u >> v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	de[1]=1;
	dfs(1,0);
	cout << f[1]%mod;
	return 0;
}
```
