这道题其实就是一个模拟，而且连决策都是自己决定的，完全可以从左上角枚举至右下角一个个判断。

问题在于如何高效的实现**下棋**与**判断落子是否可行**。

我们可以重新定义一下气：**一个联通块的气为它每个棋子四周的空格数之和**

很明显，如果直接模拟，不但会超时，而且不好实现。  
由于没有提子，我们可以用并查集进行优化。

那么就有一个新的问题：
如果棋局为
```
O..
O.X
OXX
```
黑棋的气就是 $3$ 了，中间的气重复了。  
那么我们可以在 $(2, 2)$ 位置下棋时，一次减去两口气就好了。

此时的复杂度是：$O(n^4)$，依旧超时。  
那么我没还有一个优化：  
**如果一种棋下不了一个点，那么永远也下不了。**   
别的题解已经证明很好了，这里不再赘述。

由于没下一步棋最多会影响周围 $4$ 个联通块，且最多走 $n^2$ 步棋，并查集查询的时间复杂度约为 $O(\alpha (n))$，所以总时间复杂度是：$O(n ^ 2 \alpha (n))$。

这道题还有一个细节：  
为了防止相同的联通块合并多次，我们需要可以用一个数组判重，还要注意撤销标记。

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 611, M = N * N;
#define id(x, y) (((x) - 1) * (n + 1) + (y))
#define L(i, a, b) for(int i = (a); i <= (b); i++)
int fa[M], s[M], dx[] = {0, 0, -1, 1}, dy[] = {1, -1, 0, 0}, n, v[M];
char a[N][N];
int find(int x){return fa[x] == x ? x : fa[x] = find(fa[x]);}
bool check(int x, int y, int k){
    char c = k ? 'O' : 'X';
    int t = id(x, y), t1, x1, y1;
    s[t] = 0;
    L(k, 0, 3)s[find(id(x + dx[k], y + dy[k]))]--;
    L(k, 0, 3){
        x1 = x + dx[k], y1 = y + dy[k], t1 = find(id(x1, y1));
        s[t] += (a[x1][y1] == '.');
		if(x1 < 1 || y1 < 1 || y1 > n || x1 > n || a[x1][y1] == '.')continue;
        if(a[x1][y1] > '.' && a[x1][y1] != c && s[t1] <= 0)goto end;
        if(a[x1][y1] == c && !v[t1])v[t1] = 1, s[t] += s[t1];
    }
    if(s[t] <= 0)goto end;
    L(k, 0, 3) if(a[x1 = (x + dx[k])][y1 = (y + dy[k])] == c)
        v[t1 = find(id(x1, y1))] = 0, fa[t1] = t;
    fa[t] = t, a[x][y] = c; 
    return 1;
    end:
    L(k, 0, 3)s[(t1 = find(id(x + dx[k], y + dy[k])))]++, v[t1] = 0;
    return 0;
}
void dfs(int x, int x1, int y1, int x2, int y2){
    L(i, (x ? x2 : x1), n)
    L(j, (i == (x ? x2 : x1) ? (x ? y2 : y1) : 0) + 1, n)
    if(a[i][j] == '.' && check(i, j, x)){
    	cout << i << " "<< j <<endl;
    	if(x)dfs(1 - x, x1, y1, i, j);
    	else dfs(1 - x, i, j, x2, y2);
    	return;
	}
    cout << "-1 -1" << endl;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    cin >> n;
    L(i, 1, n)L(j, 1, n)cin >> a[i][j];
    iota(fa + 1, fa + M - 2, 1);
    L(i, 1, n)
	L(j, 1, n){
		if(a[i][j] == '.')continue;
        int t = id(i, j), t1;
        L(k, 0, 3)s[t] += (a[i + dx[k]][j + dy[k]] == '.');
        if(a[i][j] == a[i][j - 1] && (t1 = find(id(i, j - 1))) != t) s[t] += s[t1], fa[t1] = t;
        if(a[i][j] == a[i - 1][j] && (t1 = find(id(i - 1, j))) != t) s[t] += s[t1], fa[t1] = t;
    }
    dfs(0, 1, 1, 1, 1);
}
```
~~最后放一下[我的博客](https://www.luogu.com.cn/user/755820)~~
