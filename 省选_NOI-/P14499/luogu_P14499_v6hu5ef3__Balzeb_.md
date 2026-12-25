[题目传送门](https://www.luogu.com.cn/problem/P14499)  
给到蓝题
## 题目描述
金字塔共 $n$ 行，字符含义为：
- `#`：表示不属于金字塔的格子；
- `.`：表示属于金字塔但不是外包石的格子；
- `C`：表示外包石。

其中第 $i$ 行只有 $n - i + 1$ 至 $n + i - 1$ 列属于金字塔的格子。  
要求将金字塔分为 $A$ 和 $B$ 两个连通块，使两边外包石的数量相等，若无合法划分则输出 `impossible`。
## Solution
设外包石的总数量为 $p$。  
显然 $p$ 为奇数时无解。  
接下来可以检查从三条初始边的外包石数量是否 $\le \frac{p}{2}$，如果成立，一定有解，可以按照特定顺序遍历：  
| 初始边 | 构成 |遍历顺序 |
|:---|:---|:---|
| 底边 | 第 $n$ 行 | 从第 $n - 1$ 行往上，每行**从两端向中间** |
| 左边 | 每行最左 2 格 | 对角线 $s = x + y$ 递增，扫**左带右边**的格子（45 度角转向） |
| 右边 | 每行最右 2 格 | 对角线 $d = x - y$ 递增，扫**右带左边**的格子（45 度角转向） |

遍历至外包石数量 $= \frac{p}{2}$ 即可。  
将初始边与遍历的点给一方，剩下的给另一方。  
具体的：
### 情况1：底行初始边
初始边 $=$ 第 $n$ 行整行；然后对 $i = n - 1, n - 2,\ldots,1$，每行依次拿最左、最右、次左、次右…… 最后中间格。

![屏幕截图 2026-09-25 011730.png](https://cdn.luogu.com.cn/upload/image_hosting/6acsrxt5.webp)
### 情况2：左初始边
初始边 $=$ 每行最左 2 格；然后 $s$ 从 $n + 3$ 到 $3 \times n - 1$ 递增，对每个 $s$，$x$ 从 $2$ 到 $n$ 递增取 $(x,s - x)$，跳过落在初始边里或超出该行的格子。

![屏幕截图 2026-09-25 011737.png](https://cdn.luogu.com.cn/upload/image_hosting/j2bq7w4s.webp)
### 情况3：右初始边
初始边 $=$ 每行最右 2 格；然后 $d$ 从 $3 - n$ 到 $n - 1$ 递增，对每个 $d$，$x$ 从 $2$ 到 $n$ 递增取 $(x,x − d)$，跳过超出该行或落在初始边里的格子。

![屏幕截图 2026-09-25 011746.png](https://cdn.luogu.com.cn/upload/image_hosting/t083j1ii.webp)
## 完备性证明
三条初始边都 $> \frac{p}{2}$ 时无解。证明：左带 $\cap$ 右带只有 $(1,n)$，$(2,n)$ 两格，故所有石头都在 $ L\cup R$ 中且 $\mid L \mid = \mid R \mid = \frac{p}{2} + 1$，两块共享格必都是石头。$n \ge 3$ 时底行属于 $L \cup R$ 的格子至多 4 个：$(n,1)$,$(n,2)$,$(n,2 \times n - 2)$，$(n,2 \times n - 1)$，于是 $\frac{p}{2} + 1 \le 4$，$p \le 6$。$p = 2$：$L \cup R$ 只有那两格，底行无石头，矛盾；$p = 4$：$L \setminus R$、$R \setminus L$ 各只剩 1 块石头，底行至多 2 块，矛盾；$p = 6 $ 恰好逼出唯一形状：顶格 $+$ 第二行中间格 $+$ 底行最左两块$+$ 底行最右两块全为外包石。这六块石头被中心的格子锁成三组，每组必须同区，而 $3 : 3$ 平分必然拆开某一组，被拆出的格子将孤立，无解。$n =2 $ 时底行即整行，同理只剩四格都为外包石一种无解形状。
## 复杂度分析
判断三条初始边各 $O(N)$；构造时每个格子至多被访问一次，为 $O(N ^ 2)$；输出 $O(N ^ 2)$。  
时间复杂度 $O(N ^ 2)$，空间复杂度 $O(N ^ 2)$，$N \le 300$ 完全足够。
## AC code
```cpp
#include<iostream>
using namespace std;
int n,m;
int cnt;
char c[305][605],ans[305][605];
void out(){
	for(int i=1;i<=n;i++){
		for(int j=1;j<2*n;j++) cout<<ans[i][j];
		cout<<'\n';
	}
}
int main(){
	cin>>n;
	for(int i=1;i<=n;i++){
		for(int j=1;j<2*n;j++){
			cin>>c[i][j];
			m+=(c[i][j]=='C');
			if(c[i][j]=='#') ans[i][j]='#';
			else ans[i][j]='A';
		}
	}
	if(m%2==1){
		cout<<"impossible";
		return 0;
	}
	//底边
	for(int i=1;i<2*n;i++) cnt+=(c[n][i]=='C');
	if(cnt*2<=m){
		for(int i=1;i<2*n;i++) ans[n][i]='B';
		for(int i=n-1;i>=1;i--){
			//从左边向中间
			if(cnt*2==m) break;
			for(int j=0;j<i;j++){
				if(cnt*2==m) break;
				ans[i][n-i+j+1]='B';
				if(c[i][n-i+j+1]=='C') cnt++;
				if(j<i-1){
					if(cnt*2==m) break;
					ans[i][n+i-j-1]='B';
					if(c[i][n+i-j-1]=='C') cnt++;
				}
			}
		}
		out();
		return 0;
	}
	//左边
	cnt=0;
	if(c[1][n]=='C') cnt++;
	for(int i=2;i<=n;i++){
		cnt+=(c[i][n-i+1]=='C');
		cnt+=(c[i][n-i+2]=='C');
	}
	if(cnt*2<=m){
		ans[1][n]='B';
		for(int i=2;i<=n;i++){
			ans[i][n-i+1]='B';
			ans[i][n-i+2]='B';
		}
		for(int i=n+3;i<=3*n-1;i++){
			if(cnt*2==m) break;
			for(int j=2;j<=n;j++){
				//x+y 斜线
				if(i-2*j>n-1) continue;
				if(cnt*2==m) break;
				ans[j][i-j]='B';
				if(c[j][i-j]=='C') cnt++;
			}
		}
		out();
		return 0;
	}
	//右边
	cnt=0;
	if(c[1][n]=='C') cnt++;
	for(int i=2;i<=n;i++){
		cnt+=(c[i][n+i-1]=='C');
		cnt+=(c[i][n+i-2]=='C');
	}
	if(cnt*2<=m){
		ans[1][n]='B';
		for(int i=2;i<=n;i++){
			ans[i][n+i-1]='B';
			ans[i][n+i-2]='B';
		}
		for(int i=3-n;i<=n-1;i++){
			if(cnt*2==m) break;
			for(int j=2;j<=n;j++){
				//x-y 斜线
				if(2*j-i<n+1) continue;
				if(cnt*2==m) break;
				ans[j][j-i]='B';
				if(c[j][j-i]=='C') cnt++;
			}
		}
		out();
		return 0;
	}
	cout<<"impossible";
	return 0;
}
```
:::info[AI 使用说明]
示意图由豆包 AI 辅助完成
:::
