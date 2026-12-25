### 分析
子序列的题，先建出子序列自动机，然后考虑在自动机上 DP 方案。设 $f_{i,j,k}$ 代表分别在三个自动机上匹配到了哪里，然后枚举所有后继状态转移即可。不考虑空串，最后答案要减一。
### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace Luo_ty{
	const int MAXN = 155;
	char x[MAXN], y[MAXN], z[MAXN];
	int xam[MAXN][26], yam[MAXN][26], zam[MAXN][26];
	int t[26];
	long long f[MAXN][MAXN][MAXN];
	long long dfs(int i, int j, int k){
		if(f[i][j][k]) return f[i][j][k];
		f[i][j][k] = 1;
		for(int op = 0;op < 26;op++){
			if(xam[i][op] && yam[j][op] && zam[k][op]){
				f[i][j][k] += dfs(xam[i][op], yam[j][op], zam[k][op]);
			}
		}
		return f[i][j][k];
	}
	int main(){
		int n, m, l;
		scanf("%s%s%s", x + 1, y + 1, z + 1);
		n = strlen(x + 1);
		m = strlen(y + 1);
		l = strlen(z + 1);
		for(int i = n;~i;i--){
			for(int j = 0;j < 26;j++){
				xam[i][j] = t[j];
			}
			if(i) t[x[i] - 'a'] = i;
		}
		for(int i = 0;i < 26;i++) t[i] = 0;
		for(int i = m;~i;i--){
			for(int j = 0;j < 26;j++){
				yam[i][j] = t[j];
				
			}
			if(i) t[y[i] - 'a'] = i;
		}
		for(int i = 0;i < 26;i++) t[i] = 0;
		for(int i = l;~i;i--){
			for(int j = 0;j < 26;j++){
				zam[i][j] = t[j];
			}
			if(i) t[z[i] - 'a'] = i;
		}
		printf("%lld", dfs(0, 0, 0) - 1);
		return 0;
	}
}
int main(){
	return Luo_ty::main();
}//International Milan is the best team.
```
