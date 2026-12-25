不是？DFS 的总用时是 DP 的三分之一！

## 思路

我的思路是：**DFS 加序列自动机。**

序列自动机是啥？？？

就是一个数组 `next[i][j]`，表达：在一个字符串中，从第 `i` 个位置以后，字符 `j` 第一次出现的位置。如果找不到，就是 `-1`。

## 定义

定义 `dfs(x, y, z)` 表示：三个字符串的 `x, y, z` 位置往后还能生成多少个公共子序列。

在 `dfs` 中枚举 $26$ 个字母。如果这三个字符串在当前位置之后都含有该字母，然后跳转到三个串中该字母的下一个位置继续 `dfs`。

## AC code

时间复杂度：最坏 $O(n^3\times|\Sigma|)$，由于加了剪枝，跳过很多重复运算，实际远远小于此。

```cpp
#include <bits/stdc++.h>
using namespace std;
using ll=long long;
const int mod=1e8;
int n;
string a, b, c;
int nexta[155][26];
int nextb[155][26];
int nextc[155][26];
int rem[155][155][155];
void bnext(string s, int next[][26]){
    int len=s.size();
    for(int i=0;i<26;i++) next[len][i]=-1;
    for(int i=len-1;i>=0;i--){
        for(int j=0;j<26;j++){
            next[i][j]=next[i+1][j];
        }
        next[i][s[i]-'a']=i;
    }
}
int dfs (int x, int y, int z){
    if(rem[x][y][z]!=-1) return rem[x][y][z];
    int ans=0;
    for(int i=0;i<26;i++){
        int nx=nexta[x][i];
        int ny=nextb[y][i];
        int nz=nextc[z][i];
        if(nx!=-1&&ny!=-1&&nz!=-1){
            ans=(ans+dfs(nx+1, ny+1, nz+1)+1)%mod;
        }
    }
    rem[x][y][z]=ans;
    return rem[x][y][z];
}
int main() {
    cin >> n >> a >> b >> c;
    memset(rem, 0xff, sizeof(rem));
    bnext(a, nexta);
    bnext(b, nextb);
    bnext(c, nextc);
    cout << dfs(0, 0, 0);
    return 0;
}
```
