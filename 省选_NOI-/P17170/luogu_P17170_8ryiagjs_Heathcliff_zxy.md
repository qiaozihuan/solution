~~滚木题~~
## 题目大意

给定一个全 `0` 的矩阵，可以对整行整列进行异或修改，问能否变成目标矩阵，并且求出最小的操作次数。

## 分析

我们有两种操作：

- **行操作**：第 $i$ 行整体异或 $x$，其中 $0 \le x \le R_i$。
- **列操作**：第 $j$ 列整体异或 $y$，其中 $0 \le y \le C_i$。

那么我们假设我们对第 $i$ 行进行了若干次操作，最终该行所有元素异或的总效果记为 $r_i$。同样的，我们把第 $j$ 列记为 $c_j$。

那么我们可以很轻松的得到矩阵 $B$ 的所有元素为 $B_{i,j} = r_i \oplus c_j$。

我们的目标是得到 $A_{i,j} = B_{i,j}$，也就是 $r_i \oplus c_j = A_{i,j}$。

我们固定 $r_0 = 0$，那么就有 $c_j = A_{0, j}$ 和 $r_i = A_{i, 0} \oplus A_{0, 0}$。

于是我们就可以得出，当矩阵可以由行和列异或得来时，四个角必须满足：

$$A_{i,j} \oplus A_{i,0} \oplus A_{0,j} \oplus A_{0,0} = 0$$

#### 推导

因为：

- $$A_{i,j} = r_i \oplus c_j$$
- $$A_{i,0} = r_i \oplus c_0$$
- $$A_{0,j} = r_0 \oplus c_j$$
- $$A_{0,0} = r_0 \oplus c_0$$

代入可得：

$$\begin{aligned}
& A_{i,j} \oplus A_{i,0} \oplus A_{0,j} \oplus A_{0,0} \\
&= r_i \oplus c_j \oplus r_i \oplus c_0 \oplus r_0 \oplus c_j \oplus r_0 \oplus c_0 \\
&= r_i \oplus r_i \oplus c_j \oplus c_j \oplus r_0 \oplus r_0 \oplus c_0 \oplus c_0 \\
&= 0
\end{aligned}$$

那么不满足这个性质的，我们就可以直接输出 `-1`。

接下来我们设 $x_i$ 为第 $i$ 行的最终异或值，设 $y_j$ 为第 $j$ 列的最终异或值，则目标为：

$$x_i \oplus y_j = a_{i,j}$$

设定 $x_0 = 0$，则 $y_j = a_{0, j}$ 和 $x_i = a_{i, 0} \oplus a_{0, 0}$。

因为每个操作只能选择不超过限制的值，只能由若干个不超过 $R_i$ 的数异或得到，$y_j$ 同理。

那么问题可以变成对每个变量 $v_k$（行或列），已知它必须等于某个值 $\text{base}_k$，且可由若干个不超过 $\text{li}_k$ 的数异或得到，问最少使用多少个这样的数。

### 判断可行性

我们要判断对于一个变量 $v$ 和限制 $L$，能否用若干个不超过 $L$ 的非负整数异或得到 $v$。

我们可以证明当且仅当 $v$ 的二进制表示中，所有高于 $L$ 的最高位的位都是 `0`。

#### 证明

设 $L$ 的最高位为 $k$（即 $2^k \le L \le 2^{k+1}$）：

- 所有可用的操作值都 $\le L \le 2^{k+1}$，所以它们的二进制表示中，第 $k+1$ 位及以上都是 `0`。
- 异或操作不会产生新的高位 `1`，所以最终结果 $v$ 的第 $k+1$ 位以及以上也必须是 `0`。

##### 例子

- 若 $L = 5$（二进制为 `101`），最高位 $k = 2$，可用值的范围为 $0 \sim 5$，所有值 $< 8$。所以结果的第 $3$ 位及以上必须为 `0`。
- $v = 7$，第 $3$ 位是 `0`，可行（$7 = 5 \oplus 2$）。
- $v = 8$，第 $3$ 位是 `1`，不可行。

当有多个变量时，它们之间可能共享操作，所以约束需要联合考虑。代码中用 `mask` 和 `val` 来维护所有变量的联合约束。

具体实现如下：

```cpp
		int N=(int)bases.size();
		mask=0,val=0;
		bool conf=false;
		for(int i=0;i<N && !conf;i++){
			int base=bases[i];
			int Rv=R_all[i];
			if(Rv==0){
				if((val&mask)!=(base&mask)){
					conf=true;
				}
				mask=(1<<30)-1;
				val=base;
			}else{
				int b=31-__builtin_clz((unsigned int)Rv);
				for(int bit=b+1;bit<30;bit++){
					int bit_val=(base>>bit)&1;
					if((mask>>bit)&1){
						if(((val>>bit)&1)!=bit_val){
							conf=true;
							break;
						}
					}else{
						mask|=(1<<bit);
						val|=(bit_val<<bit);
					}
				}
			}
		}
```

#### 代码讲解

- **情况 1：$R_v = 0$**  
  如果限制值为 `0`，那么唯一能执行的操作就是异或 `0`，所以变量必须为 `0`。  
  如果变量值不为 `0`，且该位已经被约束，检查是否冲突；然后将所有位（$0 \sim 29$）都约束为 `0`。

- **情况 2：$R_v > 0$**  
  设 $b = \lfloor \log_2 R_v \rfloor$（也就是 $R_v$ 的最高位）。  
  所有操作值都 $< 2^{b+1}$，所以变量 $\text{base}$ 的高于 $b$ 的位必须为 `0`。  
  代码检查所有高于 $b$ 的位：如果该位已被约束，检查是否与 $\text{base}$ 的该位一致；如果未被约束，则添加新约束。

### 最少操作次数

每个变量 $v$ 需要表示成若干个不超过限制的数的异或和。

#### 结论

- $v = 0$：最少操作次数为 `0`。
- $0 < v \le L$：最少操作次数为 `1`（直接使用 $v$）。
- $L < v$：最少操作次数为 `2`（要用两个 $\le L$ 的数异或得到）。
- $2^{k+1} \le v$：不可行（高位的 `1` 无法消掉）。

### 暴力思路

最直接的想法是枚举全局异或 $X$，对于每个变量计算 $\text{base}_i \oplus X$：

- $\text{base}_i \oplus X = 0$：该变量不需要操作。
- $0 < \text{base}_i \oplus X \le L_i$：该变量需要 `1` 次操作。
- $\text{base}_i \oplus X > L_i$：该变量需要 `2` 次操作。

但因为复杂度是 $O(2^n)$，因此我们要考虑优化。

### Trie 优化

我们来观察两个数：

- $5$（`101`）需要操作 $4 \oplus 1$。
- $6$（`110`）需要操作 $4 \oplus 2$。

它们都用了 `4` 这个操作，所以可以共享一次 `4` 的操作，那么总操作数就是 `3` 次。

这时候我们注意到，它们的二进制前缀是共享的，自然想到 Trie。

那么如果我们用 Trie 存储这些数：

```
         root
         /
        1
       / \
      0   1
     /     \
    1       0
```

在 Trie 中，共享的前缀对应可以共享的操作。

#### 共享操作的判定

两个变量能共享一个操作 $x$，当且仅当：

- $x$ 的二进制位是它们共同的前缀（从高位开始）。

具体来说，如果两个变量在某个高位及以上的所有位都相同，那么这些高位可以合并为一个操作。

那么考虑建 Trie。

#### 节点定义

```cpp
struct Node{
	int cnt=0;          // 经过该节点的变量个数
	int z=0;            // 有多少个变量正好等于这个值
	int ch[2];          // 子节点
	Node():cnt(0),z(0){
		ch[0]=ch[1]=-1;
	}
};
```

#### 插入操作

```cpp
		for(int base:bases){
			int u=0;
			for(int bit=29;bit>=0;bit--){
				int b=(base>>bit)&1;
				if(trie[u].ch[b]==-1){
					trie[u].ch[b]=new_node();
				}
				u=trie[u].ch[b];
			}
			trie[u].z+=1;
		}
```

#### DFS 遍历所有可能的最优选择

```cpp
void dfs(int u,int bit,int sum){
	if(u==-1 || bit<-1){
		best=max(best,sum);
		return ;
	}
	if(bit==-1){
		best=max(best,sum+trie[u].z);
		return;
	}
	if(trie[u].ch[0]==-1 && trie[u].ch[1]==-1){
		best=max(best,sum);
		return;
	}
	for(int b=0;b<2;b++){
		if(((mask>>bit)&1) && (b!=((val>>bit)&1))) continue;
		int v=trie[u].ch[b];
		if(v!=-1){
			dfs(v,bit-1,sum+trie[v].cnt);
		}else{
			best=max(best,sum);
		}
	}
}
```

#### DFS 讲解

我们最终要最小化总操作次数。由前面的结论：

- $v = 0$ 需要 `0` 次操作。
- $0 < v \le L$ 需要 `1` 次操作。
- $v > L$ 需要 `2` 次操作。

对于每个变量，它的目标值是 $\text{base}_i$，限制是 $R_i$。当我们选定一个全局偏移 $X$ 后，变量实际需要变成的值是 $\text{base}_i \oplus X$。那么单个变量需要的操作次数为：

- 若 $\text{base}_i \oplus X = 0$，贡献 `0`。
- 若 $0 < \text{base}_i \oplus X \le R_i$，贡献 `1`。
- 否则贡献 `2`。

设 $A$ 为满足 $0 < \text{base}_i \oplus X \le R_i$ 的变量个数，$Z$ 为满足 $\text{base}_i \oplus X = 0$ 的变量个数，总变量数 $N$。则总操作次数为：

$$A \times 1 + (N - A - Z) \times 2 = 2N - A - 2Z$$

我们要最小化 $2N - A - 2Z$，等价于最大化 $A + 2Z$。

**Trie 的作用**：

在 Trie 上，我们对每个变量插入两条信息：

1. 在 $\text{base} = \text{base}_i$ 的叶子节点上，`z` 加 `1`（对应 $\text{base}_i \oplus X = 0$，即 $X = \text{base}_i$ 的情况）。
2. 沿着 $\text{base}_i \oplus X \le R_i$ 的路径，在沿途节点的 `cnt` 上加 `1`（对应 $\text{base}_i \oplus X \le R_i$ 的区间覆盖）。

这样一来，当我们 DFS 走到某个节点时，`sum + trie[u].cnt` 就表示：如果沿着当前路径继续走到底（得到一个 $X$），有多少个变量满足 $\text{base}_i \oplus X \le R_i$。走到叶子（`bit = -1`）时再加上 `trie[u].z`，就得到了该 $X$ 对应的 $A + 2Z$。

**DFS 流程**：

- 从根节点出发，从高位向低位递归。
- 每层检查当前位是否有强制约束（`mask` 位为 `1`），如果有则只能走约束指定的方向，跳过不合法的分支。
- 沿某条边走到子节点 `v` 时，累加该子节点的 `cnt` 到 `sum` 中。
- 如果某个方向没有子节点，说明这个分支下没有更多信息，直接用当前 `sum` 更新 `best`。
- 递归到底层（`bit = -1`）时，`sum + trie[u].z` 就是该 $X$ 对应的 $A + 2Z$。

最终 `best` 就是所有合法 $X$ 中最大的 $A + 2Z$。

**答案 = $2N - \text{best}$**。

## 完整代码

```cpp
#include<bits/stdc++.h>
using namespace std;
struct Node{
	int cnt=0;
	int z=0;
	int ch[2];
	Node():cnt(0),z(0){
		ch[0]=ch[1]=-1;
	}
};
vector<Node> trie;
int new_node(){
	trie.push_back(Node());
	return (int)trie.size()-1;
}
int best,mask,val;
void dfs(int u,int bit,int sum){
	if(u==-1 || bit<-1){
		best=max(best,sum);
		return ;
	}
	if(bit==-1){
		best=max(best,sum+trie[u].z);
		return;
	}
	if(trie[u].ch[0]==-1 && trie[u].ch[1]==-1){
		best=max(best,sum);
		return;
	}
	for(int b=0;b<2;b++){
		if(((mask>>bit)&1) && (b!=((val>>bit)&1))) continue;
		int v=trie[u].ch[b];
		if(v!=-1){
			dfs(v,bit-1,sum+trie[v].cnt);
		}else{
			best=max(best,sum);
		}
	}
}
int main(){
	int T;
	cin>>T;
	while(T--){
		int n,m;
		cin>>n>>m;
		vector<int> R(n),C(m);
		for(int i=0;i<n;i++){
			cin>>R[i];
		}
		for(int i=0;i<m;i++){
			cin>>C[i];
		}
		vector<vector<int>> a(n,vector<int> (m));
		for(int i=0;i<n;i++){
			for(int j=0;j<m;j++){
				cin>>a[i][j];
			}
		}
		bool g=true;
		for(int i=0;i<n && g;i++){
			for(int j=0;j<m && g;j++){
				if(a[i][j]!=(a[i][0]^a[0][j]^a[0][0])){
					g=false;
					break;
				}
			}
		}
		if(!g){
			cout<<"-1\n";
			continue;
		}
		vector<int> bases,R_all;
		int as=a[0][0];
		for(int i=0;i<n;i++){
			bases.push_back(a[i][0]^as);
			R_all.push_back(R[i]);
		}
		for(int j=0;j<m;j++){
			bases.push_back(a[0][j]);
			R_all.push_back(C[j]);
		}
		int N=(int)bases.size();
		mask=0,val=0;
		bool conf=false;
		for(int i=0;i<N && !conf;i++){
			int base=bases[i];
			int Rv=R_all[i];
			if(Rv==0){
				if((val&mask)!=(base&mask)){
					conf=true;
				}
				mask=(1<<30)-1;
				val=base;
			}else{
				int b=31-__builtin_clz((unsigned int)Rv);
				for(int bit=b+1;bit<30;bit++){
					int bit_val=(base>>bit)&1;
					if((mask>>bit)&1){
						if(((val>>bit)&1)!=bit_val){
							conf=true;
							break;
						}
					}else{
						mask|=(1<<bit);
						val|=(bit_val<<bit);
					}
				}
			}
		}
		if(conf){
			cout<<"-1\n";
			continue;
		}
		trie.clear();
		trie.reserve(N*30+5);
		new_node();
		for(int base:bases){
			int u=0;
			for(int bit=29;bit>=0;bit--){
				int b=(base>>bit)&1;
				if(trie[u].ch[b]==-1){
					trie[u].ch[b]=new_node();
				}
				u=trie[u].ch[b];
			}
			trie[u].z+=1;
		}
		for(int i=0;i<N;i++){
			int base=bases[i];
			int Rv=R_all[i];
			int u=0;
			for(int bit=29;bit>=0;bit--){
				int b=(base>>bit)&1;
				int r=(Rv>>bit)&1;
				if(r==1){
					if(trie[u].ch[b]==-1){
						trie[u].ch[b]=new_node();
					}
					trie[trie[u].ch[b]].cnt+=1;
					if(trie[u].ch[b^1]==-1){
						trie[u].ch[b^1]=new_node();
					}
					u=trie[u].ch[b^1];
				}else{
					int &ch=trie[u].ch[b];
					if(ch==-1) ch=new_node();
					u=ch;
				}
			}
			trie[u].cnt++;
		}
		best=-1;
		dfs(0,29,trie[0].cnt);
		if(best==-1){
			cout<<"-1\n";
		}else{
			cout<<2*N-best<<"\n";
		}
	}
	return 0;
}
```
