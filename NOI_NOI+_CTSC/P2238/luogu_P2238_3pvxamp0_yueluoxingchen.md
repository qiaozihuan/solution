## sol
根据题意，只能往右方或下方转移，这大大的简化了问题。  
首先考虑一个朴素做法，记录一个格子和周边八个格子的状态，进行状压 DP，每次根据转移来的节点和当前节点的状态来判断是否合法，并进行转移。  
但是这一做法的时间复杂度和空间复杂度都是无法接受的。

考虑优化。  
对于每次 $n$ 和 $m$  的枚举，显然是无法省略的。  
那么我们只能考虑一下如何压缩周围八个的状态。容易发现，当前节点的正上方、正左和左上三个状态是多余的，因为左上方永远不会被用到，而上和左一定是上一步的来源，可以根据上一步的状态找到。

再仔细的思考一下，可以发现右下也是无用的状态，因为在当前位置，右下方一定是从来没有被选过的（因为所有走过的节点都在左上方），而且当前节点也不会选到右下方。

那么这样，我们的做法就明朗了。通过状态压缩记录右上、正右、正下、左下四个方向的状态，通过循环枚举当前在哪一节点，当前节点的状态，以及下一次准备转移到的节点，进行区间 DP 即可。  

转移方程想必很好写了，就是转移来源的值加上当前这一节点选的四联通块里的权值和。  

不合法状态的排除比较复杂，考虑哪些情况下会导致不合法。  


1. 新走到的位置越界；
2. 在转移来源的位置的状态下，新位置没有值
3. 新位置周围取走的物品不足 $3$ 个
4. 新位置的右上与原位置的右不同（若为向下转移），或新位置的上与原位置的右上不同（若为向右转移）

所以，使用位运算判掉这些情况，再进行转移即可。

## code
```cpp
//状压的四个方向对应的二进制的位数可以随意设计，我这里从低位到高位分别是右上、右、下、左下.
#include<bits/stdc++.h>
#define debug() cout<<"_Liyx_ is tangwang"<<endl
#define endl '\n'
using namespace std;

const int N = 1010;
int n, m;
int a[N][N];
int f[N][N][(1 << 4)];

int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	
	cin >> n >> m;
	char ch;
	for(int i = 1; i <= n; i ++){
		for(int j = 1; j <= m; j ++){
			cin >> ch;
			if(ch == '.') continue;
			a[i][j] = (int)(ch - '0');
		}
	}
	memset(f, 0x3f, sizeof f);
	for(int i = 0; i < (1 << 4); i ++) f[1][1][i] = 0;
	for(int i = 1; i <= n; i ++){
		for(int j = 1; j <= m; j ++){
			for(int lst = 0; lst < (1 << 4); lst ++){
				for(int nw = 0; nw < (1 << 4); nw ++){
					//向右走
					if(j + 1 > m) continue; // 越界
					if(!(lst & 2)) continue; // 老状态上没走
					int cnt = 0;
					cnt = ((lst & 1) != 0) + ((nw & 2) != 0) + ((nw & 4) != 0);
					if(cnt < 2) continue; // 左边肯定选了，剩下的位置至少要选两个；然后都取非是因为我们要考虑的是同时有值而不是值相等
					if(!(lst & 4) != !(nw & 8)) continue; // 原来的下和现在的左下不能冲突
					cnt = 0;
					if(nw & 1) cnt += a[i - 1][j + 2];
					if(nw & 2) cnt += a[i][j + 2];
					if(nw & 4) cnt += a[i + 1][j + 1];
					//左下不加，因为左下在上一次的下被加过了
					f[i][j + 1][nw] = min(f[i][j + 1][nw], f[i][j][lst] + cnt);
				}
				for(int nw = 0; nw < (1 << 4); nw ++){
					//向下走
					if(i + 1 > n) continue;
					if(!(lst & 4)) continue;
					int cnt = 0;
					cnt = ((lst & 8) != 0) + ((nw & 2) != 0) + ((nw & 4) != 0);
					if(cnt < 2) continue;
					if(!(nw & 1) != !(lst & 2)) continue;
					
					cnt = 0;
					if(nw & 2) cnt += a[i + 1][j + 1];
					if(nw & 4) cnt += a[i + 2][j];
					if(nw & 8) cnt += a[i + 2][j - 1];
					f[i + 1][j][nw] = min(f[i + 1][j][nw], f[i][j][lst] + cnt);
				}
			}
		}
	}

	int res = 0x3f3f3f3f;
	for(int i = 0; i < (1 << 4); i ++) res = min(res, f[n][m][i]);
	cout << res << endl;

	return 0;
}
```
