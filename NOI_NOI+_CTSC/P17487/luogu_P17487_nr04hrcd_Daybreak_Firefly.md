观察得知 $k$ 对于 $2^p$ 循环，该 p 满足 $2^p>n$。

对于一个点在进行 $k$ 次操作 $(x,j)$ 对 $(i,j)$ 的贡献设为 $f(i-x,k)$，有递推式 $f(i,j)=f(i-1,j)+f(i,j-1)$，显然就是组合数。

所以 $(x,y)$ 对 $(i,j)$ 的贡献次数是 $\binom{i-x+k-1}{k-1}*\binom{j-y+k-1}{k-1}$。

模 $2$ 意义下的 $\binom{x+y}{x}=1$，当且仅当 $x\&y=0$，可以通过 Lucas 简单证出。 

所以可以枚举每层 $k$，进行 $k$ 次前缀和，复杂度 $O(n^3+q)$。

正解考虑 bitset 优化，但是前缀和操作并不是很好优化，因为 $4096$ 一次循环，所以进行 $1$ 次前缀和和 $4095$ 次差分的结果是一样的，而差分的 $4$ 点异或是好维护的。

如果只套个 bitset 的空间直接炸了，可以只维护 $8$ 的倍数的操作数，然后每次查询对于 $k$ 对 $8$ 的模数分套即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=4000;
bitset < N > f[1<<9][N];
int n;
void init(vector<vector<bool>>F,int nn){
    n=nn;
    for(int i=0;i<n;i++)
        for(int j=0;j<n;j++)f[0][i][j]=F[i][j];
    for(int k=1;k<512;k++){
        for (int i=0;i<8;i++) f[k][i]=f[k-1][i]^(f[k-1][i]<<8);
        for (int i=8;i<n;i++) f[k][i]=f[k-1][i-8]^(f[k-1][i-8]<<8)^f[k-1][i]^(f[k-1][i]<<8);
    }
}
vector<bool>query(vector<array<int,3>>ask){
    vector<bool>ans;
    ans.reserve(ask.size());
    for(auto&q:ask){
        int k=q[0],i=q[1],j=q[2];
        k=(4096-k%4096)%4096;
        int qwq=k/8,ret=f[qwq][i][j];
        if (k%8==1){
            if (i&&j) ret^=f[qwq][i-1][j-1];
            if (i) ret^=f[qwq][i-1][j];
            if (j) ret^=f[qwq][i][j-1];
        }
        if (k%8==2){
            if (i>1&&j>1) ret^=f[qwq][i-2][j-2];
            if (i>1) ret^=f[qwq][i-2][j];
            if (j>1) ret^=f[qwq][i][j-2];
        }
        if (k%8==3){
            for (int x=i;x>=max(i-3,0);x--){
                for (int y=j;y>=max(j-3,0);y--){
                    if (x==i&&y==j) continue;
                    ret^=f[qwq][x][y];
                }
            }
        }
        if (k%8==4){
            if (i>3&&j>3) ret^=f[qwq][i-4][j-4];
            if (i>3) ret^=f[qwq][i-4][j];
            if (j>3) ret^=f[qwq][i][j-4];
        }
        if (k%8==5){
            if (i&&j) ret^=f[qwq][i-1][j-1];
            if (i) ret^=f[qwq][i-1][j];
            if (j) ret^=f[qwq][i][j-1];
            if (j>3) ret^=f[qwq][i][j-4];
            if (i&&j>3) ret^=f[qwq][i-1][j-4];
            if (i>3&&j>3) ret^=f[qwq][i-4][j-4];
            if (i>3&&j) ret^=f[qwq][i-4][j-1];
            if (i>3) ret^=f[qwq][i-4][j];            
            if (j>4) ret^=f[qwq][i][j-5];
            if (i&&j>4) ret^=f[qwq][i-1][j-5];
            if (i>3&&j>4) ret^=f[qwq][i-4][j-5];
            if (i>4&&j>4) ret^=f[qwq][i-5][j-5];
            if (i>4&&j>3) ret^=f[qwq][i-5][j-4];
            if (i>4&&j) ret^=f[qwq][i-5][j-1];
            if (i>4) ret^=f[qwq][i-5][j];
        }
        if (k%8==6){
            for (int x=i;x>=max(i-6,0);x-=2){
                for (int y=j;y>=max(j-6,0);y-=2){
                    if (x==i&&y==j) continue;
                    ret^=f[qwq][x][y];
                }
            }
        }
        if (k%8==7){
            for (int x=i;x>=max(i-7,0);x--){
                for (int y=j;y>=max(j-7,0);y--){
                    if (x==i&&y==j) continue;
                    ret^=f[qwq][x][y];
                }
            }
        }
        ans.push_back(ret);
    }
    return ans;
}
