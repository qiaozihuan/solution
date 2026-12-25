## 题外话:
**本题解为其他题解的大致总结,对于读不懂其他题解的人可以尝试阅读该题解** 

~我开始也看不懂其他题解~ 

## 正文:

定义 $C[l][r]$ 为 $l \sim r$ 的异或和。

**$O(n^6)$ 算法**：
- 定义 $f[l][r]$ 为 $l \sim r$ 是否可以合并。
- 在 $l \sim r$ 中枚举 $a, b, c, d$。
- 当满足 $f[l][a] \land f[b][c] \land f[d][r] = 1$ 且 $C[l][a] \oplus C[b][c] \oplus C[d][r] = 0$ 时，$f[l][r] = 1$；否则 $f[l][r] = 0$。
- 期望得分：$25$ 分。

**$O(n^3)$ 算法**：

- **定义**：
  - $f[l][r]$ 代表 $l \sim r$ 是否合法。
  - $F[l][r]$ 代表 $l \sim r$ 可能方案中的 $d$。
  - $g[l][i]$ 代表左端点大于等于 $l$、区间和为 $i$ 的所有合法区间中最小的 $r$。
  - $G[l][i]$ 代表 $g[l][i]$ 的 $r$ 对应的左端点。
  - $h[l][i]$ 代表 $[l, a] \oplus [b, c] = i$ 时，且 $[l, a]$ 和 $[b, c]$ 合法时的最小的 $c$。
  - $H[l][i]$ 代表 $h[l][i]$ 的 $c$ 对应的 $a$。

- **转移**：
  - 以下为 $l, r$ 循环中的操作：
    - 枚举 $d$：
      - 当 $h[l][C[d][r]] < d$ 时，$f[l][r] = 1$，$F[l][r] = d$。
      - 当 $f[l][r] = 1$ 时，$g[l][C[l][r]] = \min(g[l][C[l][r]], r)$，且当 $g[l][C[l][r]]$ 更新时 $G[l][C[l][r]] = l$。
      - 此时枚举 $i$ 来更新 $h, H$：
        - 当 $h[l][C[l][r] \oplus i] > g[r+1][i]$ 时，$h[l][C[l][r] \oplus i] = g[r+1][i]$，$H[l][C[l][r]] = r$。
  - 以下为 $l$ 循环中的操作：
    - 枚举 $i$：
      - 当 $g[l][i] > g[l+1][i]$ 时，$g[l][i] = g[l+1][i]$，$G[l][i] = G[l+1][i]$。
      - 当 $h[l][a[l] \oplus i] > g[l+1][i]$ 时，$h[l][a[l] \oplus i] = g[l+1][i]$，$H[l][a[l] \oplus i] = l$。

- **初始化**：
  - $f[i][i] = 1$。
  - $g, h$ 数组初始化为无穷大。

- **循环步骤**：
  - $l : n \to 1$。
  - $r : l+2 \to n$。
  - $d : l+2 \to r$。
  - 至此，预处理完成。

- **输出**：
  - 递归输出。
  - $\text{dfs}(l, r, cnt)$：
    - 如果 $\lnot f[l][r]$ 或 $l = r$，则返回。
    - $d = F[l][r]$。
    - $a = H[l][C[d][r]]$。
    - $b = G[a+1][C[l][a] \oplus C[d][r]]$。
    - $c = g[a+1][C[l][a] \oplus C[d][r]]$。
    - 递归调用 $\text{dfs}(l, a, cnt)$，$\text{dfs}(b, c, cnt + a - l)$，$\text{dfs}(d, r, cnt + a - l + c - b)$。
    - 记录答案 $\{l - cnt,\ b - a - cnt - 1,\ d - cnt - a + l - c + b\}$。

至此，本题解答完毕。

## 代码:

###### 我认为我的代码应该更好理解吧...

```cpp
#include<bits/stdc++.h>
using namespace std;
bool f[505][505];
int F[505][505],g[505][513],G[505][513],h[505][513],H[505][513]; 
int c[505];
int a[505];
int C(int l,int r){return c[l-1]^c[r];}
struct node{
	int x,y,z;
};
vector<node> ans;
void dfs(int l,int r,int cnt){
	if(!f[l][r]||l==r) return ;
	int d=F[l][r];
	int a=H[l][C(d,r)];
	int b=G[a+1][C(l,a)^C(d,r)]; 
	int c=g[a+1][C(l,a)^C(d,r)];
	dfs(l,a,cnt);
	dfs(b,c,cnt+a-l);
	dfs(d,r,cnt+a-l+c-b);
	ans.push_back({l-cnt,b-a-cnt+l,d-cnt-a+l-c+b});
}
void solve(){
	int n;
	cin>>n;
	for(int i=1;i<=n;i++) cin>>a[i],c[i]=c[i-1]^a[i];
	//初始化 
	memset(f,0,sizeof(f));
	memset(F,0,sizeof(F));
	memset(g,0x3f,sizeof(g));
	memset(G,0x3f,sizeof(G));
	memset(h,0x3f,sizeof(h));
	memset(H,0x3f,sizeof(H));
	for(int i=1;i<=n;i++){
		f[i][i]=1;
		g[i][a[i]]=G[i][a[i]]=i;
	}
	//求解部分
	for(int l=n;l>=1;l--){
		//求g,G,h,H
		for(int i=0;i<512;i++){
			if(g[l][i]>g[l+1][i]){
				g[l][i]=g[l+1][i];
				G[l][i]=G[l+1][i];
			}
		}//更新g,G
		 for(int i=0;i<512;i++){
			if(h[l][a[l]^i]>g[l+1][i]){
				h[l][a[l]^i]=g[l+1][i];
				H[l][a[l]^i]=l;
			}
		}//更新h,H
		for(int r=l+2;r<=n;r++){
			for(int d=l+2;d<=r;d++){
				if(f[d][r]==1&&h[l][C(d,r)]<d){
					f[l][r]=1;
					F[l][r]=d;
					break;//我已求出 
				}
			}
			if(f[l][r]==1){
				if(g[l][C(l,r)]>r){
					g[l][C(l,r)]=r;
					G[l][C(l,r)]=l;
				}
				for(int i=0;i<512;i++){
					if(h[l][C(l,r)^i]>g[r+1][i]){
						h[l][C(l,r)^i]=g[r+1][i];
						H[l][C(l,r)^i]=r;
					}
				}
			}
		}
	}//求完了
	//输出 
	if(f[1][n]){
		cout<<"Huoyu"<<endl;
		ans.clear();
		dfs(1,n,0);
		cout<<ans.size()<<endl;
		for(auto i:ans)cout<<i.x<<" "<<i.y<<" "<<i.z<<endl;
	}else{
		cout<<"Shuiniao"<<endl;
	} 
}
int main(){
	int t;
	cin>>t;
	while(t--)solve();
	return 0;
} 
```

可能有点小错误，也可以指出
