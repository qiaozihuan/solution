# 背包+各种优化

如题，设 $f_{k,i,j,l,g}$ 为在前 $k$ 个 $idea$，坐标 $(i,j)$ 时，能否满足 $l,g$ 两个指数。

## 首先解决坐标问题

如题，这是一个六向图：
    
```
    |  / 
    
    |/   
---------
   /|
  
 /  |
```

可以发现，它的方向无非就是向上向下向左向右，向左下与右上。

然后就能转换成二维图了。

然后设 $a_{i,j}$ 为在第 $i$ 个  $idea$ 选择的 $j$ 个方向的参数，便可以省去方向数组。

## 然后是 DP

很明显，如果不考虑各种杂七杂八的优化的话:
1. 第一层循环枚举 $k$，$O(n)$ 时间复杂度。
2. 第二层循环与第三层循环枚举坐标。
3. 第三层循环枚举指数 $l$，由于 $p\le100$，所以约等于 $O(n)$。
4. 第四层循环枚举指数 $g$，与 $l$ 同理，$O(n)$ 复杂度。

综合下来，你会得到一个 $O(N^5)$ 空间复杂度的 DP，别说收获满屏幕的 $MLE$，编译都过不了。


## 考虑优化

首先，我们发现 $f_{k,i,j,l,g}$ 中的 $k$ 维度的转移固定从 $k-1$ 而来，所以我们可以将其压为滚动数组 $f_{0/1,i,j,l,g}$，这样就可以通过异或和按位与 & 求奇偶取得状态。

其次，我们可以发现 $f_{0/1,i,j,l,g}$ 存的不是 $0$ 就是 $1$，考虑用 bitset 优化常数，以右移代替 $+1$，左移代替 $-1$，按位或代替普通或。

但事实上，我们的算法的时间复杂度还是 $O(N^5)$，需要再压一维才能卡过。

这里介绍个玄学方法：

### 随机化！！！

我们可以发现，这道题无非就是一个点在图上走来走去，也就是随机游走，由于随机游走的平均期望为 $\sqrt n$ 所以可以直接将坐标压为步数，将 $n^2$ 压成 $2\sqrt n$。

可以用 `random_shuffle` 函数将 $a$ 随机化，这样更能模拟随机游走的情况。

得出最后的状态设置 $f_{i(0/1),l,g,j}$ 为在第 $i$ 个 $idea$ 走了 $j$ 步时，能否满足指数为 $l,g$。

$Code$:
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 1e2+10;
int n , mod , a[N][N/2],be,en;
bitset<N/2> f[2][N][N][N/2];

signed main(){
    scanf("%lld%lld",&n,&mod);
    int s = sqrt(n)+2;
    for(int i = 1;i <= n; i++)
        for(int j = 1; j <= 12;j++)
            scanf("%lld",&a[i][j]);
    scanf("%lld%lld",&be,&en);  
    random_shuffle(a+1,a+n+1);

    f[0][0][0][s][s]=1;
	
    for(int i = 1; i <= n; i++)
        for(int l = 0;l < mod; l++)
            for(int g = 0; g < mod; g++)
                for(int j = 0 ;j <= s * 2; j++){
                    f[i&1][l][g][j].reset();
                    f[i&1][l][g][j] |= f[(i&1)^1][(l-a[i][1]+mod)%mod][(g-a[i][2]+mod)%mod][j]<<1;
                    f[i&1][l][g][j] |= f[(i&1)^1][(l-a[i][3]+mod)%mod][(g-a[i][4]+mod)%mod][j+1];
                    f[i&1][l][g][j] |= f[(i&1)^1][(l-a[i][5]+mod)%mod][(g-a[i][6]+mod)%mod][j+1]>>1;
                    f[i&1][l][g][j] |= f[(i&1)^1][(l-a[i][7]+mod)%mod][(g-a[i][8]+mod)%mod][j]>>1;
                    f[i&1][l][g][j] |= f[(i&1)^1][(l-a[i][9]+mod)%mod][(g-a[i][10]+mod)%mod][j-1];
                    f[i&1][l][g][j] |= f[(i&1)^1][(l-a[i][11]+mod)%mod][(g-a[i][12]+mod)%mod][j-1]<<1;
				}
    puts(f[n & 1][be][en][s][s]?"Chaotic Evil":"Not a true problem setter");
    return 0;
}
```
