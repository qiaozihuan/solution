一篇给你把式子列出来的题解。

---

可爱 dp 题，充分练习一些基本技巧。

翻译一下题目：对于所有总共 $m$ 的血量分配方案和每个位置 $0/1$ 分配方案，求出活下来的人的权值乘积和。

从左往右确定就行，我们需要在考虑到每个人的时候就确定他活没活下来。

第一种情况是现在还没有类型 $1$ 的人需要活下来，也就是可以有类型 $0$ 活下来（干掉左边过来的所有类型 $1$）。我们设 $f_{i,j,k}$ 表示考虑前 $i$ 个人，总血量用了 $j$，还有总血量 $k$ 的类型 $1$ 跟了过来需要被打败。

第二种情况是**存在**类型 $1$ 的人需要活下来，也就是**不能**有类型 $0$ 活下来。我们设 $g_{i,j,k}$ 表示考虑前 $i$ 个人，总血量用了 $j$，还有 $k$ 的总血量容错可以被类型 $0$ 的消耗。

接下来考虑转移，一共是 $7$ 种：

1. 当前位置是类型 $0$，被打爆了：$f_{i,j,k}\to f_{i+1.j+a_i,k-a_i}$。
2. 当前位置是类型 $0$，被打爆了：$g_{i,j,k}\to g_{i+1.j+a_i,k-a_i}$。
3. 当前位置是类型 $0$，活下来：$p_{i+1}\times f_{i,j,k}\to f_{i+1.j+a_i,0}$（$k<a_i$）。
4. 当前位置是类型 $1$，未来会被打爆：$f_{i,j,k}\to f_{i+1.j+a_i,k+a_i}$。
5. 当前位置是类型 $1$，未来会被打爆：$g_{i,j,k}\to g_{i+1.j+a_i,k+a_i}$。
6. 当前位置是类型 $1$，会一直活下来：$p_{i+1}\times g_{i,j,k}\to g_{i+1.j+a_i,a_i-1}$（更新容错为 $a_i-1$）。
7. 当前位置是类型 $1$，会一直活下来：$p_{i+1}\times f_{i,j,0}\to g_{i+1.j+a_i,a_i-1}$（要求之前没有活下来的类型 $1$）。

但是现在有个很大的问题，第五种转移不能保证这个类型 $1$ 真的未来会被打爆，也就是严格包括了它不被干掉的情形。

那就容斥呗，钦定他不被干掉，容斥系数变成 $-1$ 加一条转移：

8. $-g_{i,j,k}\to g_{i+1.j+a_i,a_i-1}$。

可以和第六条一起算。

直接做需要枚举 $a_i$，是 $O(n^4)$ 的，考虑优化。

不难发现全都能前缀和放一起转移，但是这样推对我来说会觉得太需要脑子了，我有另一个角度。

给每条转移分开考虑，然后这样做：

不难发现我们不关心 $a_i$ 具体数值（或许只要知道其和 $k$ 大小关系就行）。不妨加一个自转移，每次转移是保持 $i$ 不变然后给 $a_i$ 增加 $1$，或者正常贡献到 $f_{i+1}/g_{i+1}$，真的很直观。

转移 $6,7,8$？这东西啥都不需要，不管 $k$ 直接全加起来然后转移就行了。

于是时间复杂度降低到 $O(n^3)$，常数大但是时间宽飞了。

代码没啥参考意义，半中间来打的比赛，着急过题所以堆得太长了。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int MOD=998244353;
void upd(int &x,int y){x+=y;if(x>=MOD)x-=MOD;}
int n,m,a[505],p[505];
int f[2][505][505]; // no al 1, k = 0 is ok
int g[2][505][505]; // have al 1, inex
int tmp[505][505];
signed main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++) cin>>p[i];
	f[0][0][0]=1;
	for(int i=0;i<=n;i++){
		for(int j=0;j<=m;j++)for(int k=0;k<=j;k++) f[i&1^1][j][k]=g[i&1^1][j][k]=0;
		if(a[i+1]){
            // 转移参考这一部分即可，优化部分建议自己推
			for(int j=0;j<=m-a[i+1];j++)for(int k=0;k<=j;k++){
				int cf=f[i&1][j][k],cg=g[i&1][j][k];
				// 0 dead
				if(k>=a[i+1]) upd(f[i&1^1][j+a[i+1]][k-a[i+1]],cf);
				if(k>=a[i+1]) upd(g[i&1^1][j+a[i+1]][k-a[i+1]],cg);
				// 0 alive
				if(k<a[i+1]) upd(f[i&1^1][j+a[i+1]][0],cf*p[i+1]%MOD);
				// 1 dead
				upd(f[i&1^1][j+a[i+1]][k+a[i+1]],cf);
				upd(g[i&1^1][j+a[i+1]][k+a[i+1]],cg); // including 1 al
				upd(g[i&1^1][j+a[i+1]][a[i+1]-1],MOD-cg); // sub it
				// 1 alive
				if(k==0) upd(g[i&1^1][j+a[i+1]][a[i+1]-1],cf*p[i+1]%MOD);
				upd(g[i&1^1][j+a[i+1]][a[i+1]-1],cg*p[i+1]%MOD);
			}
			continue;
		}
		// 0 dead
		for(int j=0;j<=m;j++)for(int k=0;k<=j;k++) tmp[j][k]=0;
		for(int j=0;j<=m;j++)for(int k=0;k<=j;k++){
			int cf=f[i&1][j][k],ctmp=tmp[j][k];
			if(k) upd(tmp[j+1][k-1],ctmp);
			if(k) upd(tmp[j+1][k-1],cf);
			upd(f[i&1^1][j][k],tmp[j][k]);
		}
		for(int j=0;j<=m;j++)for(int k=0;k<=j;k++) tmp[j][k]=0;
		for(int j=0;j<=m;j++)for(int k=0;k<=j;k++){
			int cg=g[i&1][j][k],ctmp=tmp[j][k];
			if(k) upd(tmp[j+1][k-1],ctmp);
			if(k) upd(tmp[j+1][k-1],cg);
			upd(g[i&1^1][j][k],tmp[j][k]);
		}
		// 0 al
		for(int j=0;j<=m+1;j++)for(int k=0;k<=j+1;k++) tmp[j][k]=0;
		for(int j=0;j<=m;j++)for(int k=0;k<=j;k++){
			int cf=f[i&1][j][k],ctmp=tmp[j][k+1];
			if(k==0) upd(ctmp,tmp[j][k]);
			upd(tmp[j+1][k],ctmp);
			upd(tmp[j+1][k],cf);
			if(k==0) upd(f[i&1^1][j][k],tmp[j][k]*p[i+1]%MOD);
		}
		// 1 dead
		for(int j=0;j<=m;j++)for(int k=0;k<=j;k++) tmp[j][k]=0;
		for(int j=0;j<=m;j++)for(int k=0;k<=j;k++){
			int cf=f[i&1][j][k],ctmp=tmp[j][k];
			upd(tmp[j+1][k+1],ctmp);
			upd(tmp[j+1][k+1],cf);
			upd(f[i&1^1][j][k],tmp[j][k]);
		}
		for(int j=0;j<=m;j++)for(int k=0;k<=j;k++) tmp[j][k]=0;
		for(int j=0;j<=m;j++)for(int k=0;k<=j;k++){
			int cg=g[i&1][j][k],ctmp=tmp[j][k];
			upd(tmp[j+1][k+1],ctmp);
			upd(tmp[j+1][k+1],cg);
			upd(g[i&1^1][j][k],tmp[j][k]); // including 1 al
		}
		// 1 al
		for(int j=0;j<=m;j++){
			int cf=f[i&1][j][0],sg=0;
			for(int k=0;k<=j;k++) upd(sg,g[i&1][j][k]);
			for(a[i+1]=1;a[i+1]+j<=m;a[i+1]++){
				upd(g[i&1^1][j+a[i+1]][a[i+1]-1],MOD-sg); // sub it here
				upd(g[i&1^1][j+a[i+1]][a[i+1]-1],cf*p[i+1]%MOD);
				upd(g[i&1^1][j+a[i+1]][a[i+1]-1],sg*p[i+1]%MOD);
			}
		}
	}
	int ans=0;
	upd(ans,f[n&1][m][0]);
	for(int k=0;k<=m;k++) upd(ans,g[n&1][m][k]);
	cout<<ans;
	return 0;
}
```
