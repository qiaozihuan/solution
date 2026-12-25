题解里的做法太好理解了，给一个比较屎的做法。\
我们考虑把所有的菜分成三类
- 已经完成了，那么这个菜的类型不需要考虑。
- $A$ 类，出现了 $1$ 次，那么我们还需要填 $1$ 份。设有 $A$ 种。
- $B$ 类，没有出现过，我们还需要填 $2$ 份，设有 $B$ 种。

那么空位的总数就是 $A+2\times B$。\
我们考虑不合法的事件。$A$ 类的填补方案不合法就是需要填的数刚好在已经定好的数的旁边。$B$ 类不合法就是占据两个相邻的空位。我们设不合法事件集合为 $S$，我们设 $f_S$ 是强制 $S$ 种所有不合法事件发生的方案数，那么可以容斥
$$
\text{Ans}=\sum_S (-1)^{|S|}\times f_S
$$
进一步，我们发现
- $A$ 类的块只能贴在连续 $0$ 段的端点，理由是下面的图（以初始摆盘 `1 0 0 0 2 0` 为例）：
  ![](https://cdn.luogu.com.cn/upload/image_hosting/b6mcsggr.webp)
  但是这样区间有可能互相影响，比如说途中的菜 $2$，既可以放在已经定的 $2$ 的左边，也可以放在右边。除了这种情况，其他段之间没有任何联系，可以各算各的。
- $B$ 类的块只能在连续的 $0$ 的内部。

那么我们设 $f_{i,j,s}$ 表示已经选择了 $i$ 个 $B$ 类的不合法块，$j$ 个 $A$ 类的不合法块。对于当前这段左边 $A$ 类菜，如果被上一段用了就是 $1$，否则是 $0$。显然的初始状态 $f_{0,0,0}=1$。那么我们考虑第 $k$ 段长度为 $L$。枚举三个量，$x,y,z$，分别对应左端点要不要放左边 $A$ 类菜的不合法块，右端点要不要放左边 $A$ 类菜的不合法块，与段内部有多少个 $B$ 类的不合法块。\
如果左右端点放了 $A$ 类的不合法块，那么剩下的位置 $M=L-x-y$。每个 $B$ 类不合法块占两个相邻位置，那么方案数是 $\binom{M-z}{z}$。也就是我们确定 $z$ 个菜的位置，剩下 $M-z$ 个菜再选择 $z$ 个位置填充即可。当前已经用了 $i$ 个 $B$ 类菜做不合法块，还剩 $B−i$ 个。从中选 $z$ 个，并安排到这 $z$ 个不合法块上，方案数是 $P(B-i,z)$，段内的总贡献就是
$$\binom{M-z}{z} \times P(B-i,z)$$
我们固定 $(x,y,z)$。设 $\text{se}_k$ 表示第 $k$ 段和第 $k+1$ 段是否夹着同一个 $A$ 类菜，那么 $(i,j,k)$ 转移到的新状态就是
$$
\begin{cases}
i'=i+z\\
j'=j+x+y\\
s'=[\text{se}_k=1∧y=1]
\end{cases}
$$
那么我们分情况讨论。（注意可能本段刚加进去的方案会在同一段的后续枚举中再次被使用，需要记 $\text{tmp}$）
- $s=0$ 的时候，$x$ 可取 $0/1$，那么
  $$\text{tmp}_{i',j',s'}→\text{tmp}_{i',j',s'}+f_{i,j,0}\times \binom{L_k-x-y-z}{z} \times P(B-i,z)$$
- $s=1$ 的时候强制 $x=0$，那么
  $$\text{tmp}_{i',j',s'}→\text{tmp}_{i',j',s'}+f_{i,j,1}\times \binom{L_k-y-z}{z} \times P(B-i,z)$$

那么我们考虑容斥答案。枚举状态 $(i,j,s)$，状态与定义一样。剩余的元素数量中还有 $B-i$ 个 $B$ 类菜没有强制配对，还有两份。$A-j$ 个 $A$ 类菜没有强制绑相等的菜，每一个还有一份。每个剩余 B 类菜的两份完全相同，交换不产生新方案，共 $B-i$ 个。那么答案就是
$$
\text{ans}=\sum_{i=0}^B\sum_{j=0}^A\sum_{s=0}^1(-1)^{i+j}f_{i,j,s}\times \frac{(2\times (B-i)+(A-j))!}{2^{B-i}}
$$
时间复杂度是
$$
O(\sum_k BA\times L_k)=O(BAn)≈O(n^3)
$$
的。题目中给了 $n\le 100$，是完全可行的。
```c++
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N = 205;
const int Mod = 1e9 + 7;

int T,n,m,A,B,c;
int a[N],b[N];
int sl[N],sr[N],se[N],s1[N],s2[N];
int fac[N],ifac[N],qw[N];
int f[N][N][2],tmp[N][N][2];

int ksm(int x,int y){
    int z = 1;
    x %= Mod;
    while(y){
        if(y & 1) z = z * x % Mod;
        x = x * x % Mod;
        y >>= 1;
    }
    return z;
}

int C(int x,int y){
    if(x < 0 || y < 0 || x < y) return 0;
    return fac[x] * ifac[y] % Mod * ifac[x - y] % Mod;
}

int P(int x,int y){
    if(x < 0 || y < 0 || x < y) return 0;
    return fac[x] * ifac[x - y] % Mod;
}

void init(){
    fac[0] = 1;
    for(int i = 1;i < N;i ++) fac[i] = fac[i - 1] * i % Mod;
    ifac[N - 1] = ksm(fac[N - 1],Mod - 2);
    for(int i = N - 2;i >= 0;i --) ifac[i] = ifac[i + 1] * (i + 1) % Mod;
    int iv2 = ksm(2,Mod - 2);
    qw[0] = 1;
    for(int i = 1;i < N;i ++) qw[i] = qw[i - 1] * iv2 % Mod;
}

signed main(){
	freopen("introversion.in","r",stdin);
	freopen("introversion.out","w",stdout);
    init();
    scanf("%lld",&T);
    while(T --){
        scanf("%lld",&n);
        m = n << 1;
        for(int i = 0;i <= n;i ++) b[i] = 0;
        int v = 0;
        for(int i = 1;i <= m;i ++){
            scanf("%lld",&a[i]);
            b[a[i]] ++;
            if(i > 1 && a[i] && a[i] == a[i - 1]) v = 1;
        }
        if(v){ puts("0"); continue; }

        A = B = 0;
        for(int i = 1;i <= n;i ++){
            if(b[i] == 1) A ++;
            else if(!b[i]) B ++;
        }

        c = 0;
        for(int i = 1;i <= m;){
            if(a[i]){ i ++; continue; }
            int j = i;
            while(j <= m && !a[j]) j ++;
            j --;
            c ++;
            s1[c] = i;
            s2[c] = j;
            sl[c] = (i > 1 && a[i - 1] && b[a[i - 1]] == 1) ? 1 : 0;
            sr[c] = (j < m && a[j + 1] && b[a[j + 1]] == 1) ? 1 : 0;
            i = j + 1;
        }

        for(int k = 1;k < c;k ++){
            se[k] = 0;
            if(sr[k] && sl[k + 1] && s2[k] + 2 == s1[k + 1])
                se[k] = 1;
        }
        se[c] = 0;

        for(int i = 0;i <= B;i ++)
            for(int j = 0;j <= A;j ++)
                f[i][j][0] = f[i][j][1] = 0;
        f[0][0][0] = 1;

        for(int k = 1;k <= c;k ++){
            int L = s2[k] - s1[k] + 1;
            for(int i = 0;i <= B;i ++)
                for(int j = 0;j <= A;j ++)
                    tmp[i][j][0] = tmp[i][j][1] = 0;

            for(int i = 0;i <= B;i ++){
                for(int j = 0;j <= A;j ++){
                    int cur = f[i][j][0];
                    if(cur){
                        int xmax = sl[k] ? 1 : 0;
                        for(int x = 0;x <= xmax;x ++){
                            int ymax = sr[k] ? 1 : 0;
                            if(x + ymax > L) ymax = L - x;
                            for(int y = 0;y <= ymax;y ++){
                                int M = L - x - y;
                                if(M < 0) continue;
                                for(int z = 0;z <= M / 2;z ++){
                                    int ni = i + z;
                                    int nj = j + x + y;
                                    if(ni > B || nj > A) break;
                                    int w = C(M - z,z) * P(B - i,z) % Mod;
                                    if(!w) continue;
                                    int nz = (se[k] && y) ? 1 : 0;
                                    tmp[ni][nj][nz] = (tmp[ni][nj][nz] + cur * w) % Mod;
                                }
                            }
                        }
                    }
                    cur = f[i][j][1];
                    if(cur){
                        int ymax = sr[k] ? 1 : 0;
                        if(ymax > L) ymax = L;
                        for(int y = 0;y <= ymax;y ++){
                            int M = L - y;
                            if(M < 0) continue;
                            for(int z = 0;z <= M / 2;z ++){
                                int ni = i + z;
                                int nj = j + y;
                                if(ni > B || nj > A) break;
                                int w = C(M - z,z) * P(B - i,z) % Mod;
                                if(!w) continue;
                                int nz = (se[k] && y) ? 1 : 0;
                                tmp[ni][nj][nz] = (tmp[ni][nj][nz] + cur * w) % Mod;
                            }
                        }
                    }
                }
            }
            for(int i = 0;i <= B;i ++)
                for(int j = 0;j <= A;j ++){
                    f[i][j][0] = tmp[i][j][0];
                    f[i][j][1] = tmp[i][j][1];
                }
        }

        v = 0;
        for(int i = 0;i <= B;i ++){
            for(int j = 0;j <= A;j ++){
                for(int k = 0;k < 2;k ++){
                    int cur = f[i][j][k];
                    if(!cur) continue;
                    if((i + j) & 1) cur = (Mod - cur) % Mod;
                    int rem = 2 * (B - i) + (A - j);
                    int coe = fac[rem] * qw[B - i] % Mod;
                    v = (v + cur * coe) % Mod;
                }
            }
        }
        printf("%lld\n",v);
    }
    return 0;
}
```
