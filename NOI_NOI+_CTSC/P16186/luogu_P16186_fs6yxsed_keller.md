# P16186 [LBA-OI R1 C] 策定乾坤 题解

## 题目大意

给定 $m$ 个环，通过 $m-1$ 条边将它们连接成一个树状结。我们需要计算在该结构中选 $n$ 条边，使得最终图是一个**基环树森林**的方案数。

**基环树森林**定义：每个连通块有且仅有一个环。

---

## 树形 dp 过程

### 状态定义
对于每一个环 $u$，定义以下两个状态：
* $f(u, 1)$：以 $u$ 为根的子树已经形成了合法的基环树森林（即子树内每个连通块都有且仅有一个环）。
* $f(u, 0)$：以 $u$ 为根的子树还缺少一个环。这个“缺口”需要通过环 $u$ 与其父节点的连接点上传，期待父节点所在的连通块提供一个环。

### 节点权值的合并（$W _ {0}, W _ {1}$）
对于环 $u$ 上的某一个点 $i$，可能有若干个子环 $v$ 挂载在它上面。我们需要先合并 these 子树的状态：
* **$W _ {0} [i]$（不提供环）**：点 $i$ 及其下方子树不向环 $u$ 提供环。
    $$W _ {0} [i] = \prod _ {v \in child(u, i)} (f(v, 0) + f(v, 1))$$
* **$W _ {1} [i]$（提供一个环）**：点 $i$ 及其下方子树**恰好**向环 $u$ 提供了一个环。
    $$W _ {1} [i] = \sum _ {v \in child(u, i)} \left( f(v, 1) \cdot \prod _ {k \neq v} (f(k, 0) + f(k, 1)) \right)$$

---

## 环上矩阵转移

我们将环 $u$ 看作一条首尾相接的链，利用矩阵维护状态向量 $\begin{bmatrix} C \\ D \end{bmatrix}$。其中 $C$ 表示当前路径已包含环（满足要求），$D$ 表示当前路径尚缺环。

### 转移矩阵构造
* **节点矩阵 $T$**：
    $$T = \begin{bmatrix} W _ {0} + W _ {1} & W _ {1} \\ W _ {0} & W _ {0} \end{bmatrix}$$
    * **第一行（$C _ {next}$）**：若当前已满足或新加入的点提供了环（$W _ {1}$），状态变为 $C$。
    * **第二行（$D _ {next}$）**：若当前点仅为 $W _ {0}$ 且此处环边断开，则状态保持或变为 $D$。

* **跳跃矩阵 $J$**：
    用于处理两个挂载了子树的点之间距离为 $\Delta$ 的空边。
    $$J = \begin{bmatrix} 1 & 0 \\ \Delta - 1 & 1 \end{bmatrix}$$



### $f(u, 1)$ 与 $f(u, 0)$ 的计算逻辑

#### **计算 $f(u, 1)$（内部成环）**
设全环的复合矩阵为 $M _ {all} = \prod (J \cdot T _ {i})$。
利用矩阵的 **迹** 理论，环形方案数为 $Tr(M _ {all}) = M _ {00} + M _ {11}$。但需要排除原始环边全断且子树也未提供环的纯树情况：
$$f(u, 1) = (Tr(M _ {all}) - \prod W _ {0}[i]) \pmod{998244353}$$

#### **计算 $f(u, 0)$（向上请求连环）**
此时环 $u$ 的边必须断开，且连接父节点的 `root` 点不能自发产生环。
* **特殊处理**：在处理 `root` 点时，将矩阵强制设为 $T _ {root} = \begin{bmatrix} W _ {0} & W _ {0} \\ 0 & 0 \end{bmatrix}$。这保证了 `root` 点不贡献 $W _ {1}$，且必须向上传递 $D$ 状态。
* **计算**：$f(u, 0) = Tr(M _ {tree})$，即绕行一周后的的方案总数。

最终根节点环的 $f(1, 1)$ 即为所求。

**复杂度分析**：
* **时间复杂度**：$\mathcal{O}(N \log N)$（瓶颈在于排序）。
* **空间复杂度**：$\mathcal{O}(N+M)$。

---

参考代码如下：
```cpp
#include<bits/stdc++.h>
#define int long long
#define double long double
using namespace std;
const int mod=998244353;
int m,a[500010],to_fa[500010],f0[500010],f1[500010];
vector<vector<int>> vec[500010];
struct Mat{
	int v[2][2]={};
	Mat(){};
	Mat(int x){v[0][0]=v[1][1]=1;}
	Mat(int a1,int a2,int a3,int a4){
		v[0][0]=a1,v[0][1]=a2,v[1][0]=a3,v[1][1]=a4;
	}
};
Mat operator *(Mat x,Mat y){
	Mat ans;
	for(int i=0;i<2;i++)
		for(int k=0;k<2;k++)
			for(int j=0;j<2;j++)
				ans.v[i][j]=(ans.v[i][j]+x.v[i][k]*y.v[k][j])%mod;
	return ans;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>m;
	for(int i=1;i<=m;i++) cin>>a[i];
	for(int u=2;u<=m;u++){
		int v,i1,i2;
		cin>>v>>i1>>i2;
		vec[v].push_back({u,i1,i2});
		to_fa[u]=i1;
	}
	for(int u=m;u>=1;u--){
		unordered_map<int,pair<int,int>> w;
		for(auto t:vec[u]){
			int v=t[0],vu=t[2];
			if(w.find(vu)==w.end()) w[vu]={1,0};
			int t1=(f0[v]+f1[v])%mod;
			w[vu]={w[vu].first*t1%mod,(w[vu].second*t1%mod+w[vu].first*f1[v]%mod)%mod};
		}
		int base=(u==1)?0:to_fa[u];
		if(w.find(base)==w.end()) w[base]={1,0};
		vector<pair<int,pair<int,int>>> vec1;
		for(auto kv:w)	vec1.push_back({(kv.first-base+a[u])%a[u],kv.second});
		sort(vec1.begin(),vec1.end());
		Mat m1=Mat(1),m2=Mat(1);
		int ds=1;
		for(int i=0;i<vec1.size();i++){
			auto [cp,w]=vec1[i];
			auto [w0,w1]=w;
			int np;
			if(i==vec1.size()-1) np=a[u];
			else np=vec1[i+1].first;
			Mat J=Mat(1,0,(np-cp-1)%mod,1);
			Mat T=Mat((w0+w1)%mod,w1,w0,w0);
			m1=(J*T)*m1;
			if(i==0) m2=J*Mat(w0,w0,0,0);
			else m2=(J*T)*m2;
			ds=ds*w0%mod;
		}
		f1[u]=(m1.v[0][0]+m1.v[1][1]-ds+mod)%mod;
		f0[u]=(m2.v[0][0]+m2.v[1][1])%mod;
	}
	cout<<f1[1];
	return 0;
}
```
