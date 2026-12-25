**声明：双倍经验[P3147](https://www.luogu.com.cn/problem/P3147)（本蒟蒻就是从那来的）**

首先，我们用一个动态数组 $f_{i,j}$ 维护 $a_i$ 中第  $i$ 项转化成 $j$ 所需要的序列长度。鉴于要找到序列长度的最小值，所以用 $g_i$ 来表示第 $i$ 项合并完后的到第 $i$ 项前的最小序列长度。

遍历时（因为可能整个数列都可以合并所以遍历时 $j$ 的范围要和 $n$ 的范围一样），用 $now$ 表示当前 $i$ 转化成的数值，$Last$ 表示当前在数列中接下来需要进行合并的位置。那么我们根据 $f_{i,j}$ 的定义可以容易想到:

在接下来的数可以合并的情况下，有：

 $$f_{i,j} = f_{Last,now - 1 - a[Last]} + f_{i,j - 1}$$ 

此时区间长度要取更小则有：

 $$g_i = \min(g_i, 1 +g_{i - f{i, j}})$$ 

我们知道不相同的数无法合并，但小的数可以通过合并来增大自身数值，但大的数无论如何合并也无法减少自身数值。

所以我们便知道当 $now - 1 < a_{Last}$ 时或当 $now - 1 - a_{Last}$ 比 $f_i$ 当前的长度大时便不可能再进行合并，所以跳出。

浅浅放下蒟蒻的代码：


```cpp
int n, m, a[N], g[N];
vector<int> f[N];
int main(){
    n = read(); 
    for(int i = 1;i <= n;i ++ ){
        a[i] = read();
        f[i].push_back(1);
        g[i] = g[i - 1] + 1;
        for(int j = 1;j < 1000000; j++ ){

            int now = a[i] + j, Last = i - f[i][j - 1];

            if(a[Last] > now - 1 || now - 1 - a[Last] >= f[Last].size()) break;

                f[i].push_back(f[Last][now - 1 - a[Last]] + f[i][j - 1]);
                g[i] = min(g[i],1 + g[i - f[i][j]]);

        }
    }
    printf("%d", g[n]);
    return 0;
}
```
