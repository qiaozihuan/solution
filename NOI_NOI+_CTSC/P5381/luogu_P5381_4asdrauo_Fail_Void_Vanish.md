对于这个式子：

$$f_k(x) = \sum_{i=1}^{k} \lvert a_ix+b_i\rvert$$

我们看这个绝对值，可以想到以前做过题目，给定 $\{a_i\}$，求 $\sum\limits_{i = 1} \lvert x - a_i\rvert$ 的最小值，$x$ 可以为任意实数。

于是我们想到把这个式子转化一下：

$$\begin{aligned}f_k(x)&=\sum_{i=1}^{k} \lvert a_ix+b_i\rvert \\ &= \lvert a_i \rvert\lvert x + \dfrac{b_i}{a_i} \rvert \\ &= \lvert a_i \rvert \lvert x - \left(-\dfrac{b_i}{a_i}\right)\rvert\end{aligned}$$

也就是我们可以把它当成插入 $\lvert a_i \rvert$ 个值为 $\left(-\dfrac{b_i}{a_i}\right)$ 的点，$x$ 即为这 $\sum \lvert a_i \rvert $ 个点的中位数。

注意有一种 corner case 会使得这个式子不对，就是 $a_i = 0$，此时 $a_i$ 不能提出，因此特判，只要加上 $\lvert b_i \rvert$ 即可，不插点。

又注意到当 $a_i < 0$ 的时候，我们可以把 $a_i \gets -a_i$，$b_i \gets -b_i$ 即可，这样还是成立的，可以看第二个等号后面的理解。

我们把这个抛入 FHQ 中，每次加入一个点的权值为 $-\dfrac{b_i}{a_i}$，个数为 $a_i$，这个有点像词频压缩，但是具体实现的时候没必要词频压缩。

然后这就是 FHQ 板子，直接套即可。

```cpp

struct FHQ {
    int idx = 0 ,rt = 0 ,ls[N] ,rs[N] ; double sz[N] ;
    double cnt[N] ,sum[N];
    double val[N] ;
    int pri[N] ;

    inline int newnode(double v ,int sums){
        val[++ idx] = v ,pri[idx] = rand() ;
        sz[idx] = cnt[idx] = sums ;
        sum[idx] = v * sums;
        return idx;
    }

    inline void pushup(int u){
        sz[u] = sz[ls[u]] + sz[rs[u]] + cnt[u];
        sum[u] = sum[ls[u]] + sum[rs[u]] + cnt[u] * val[u];
    }
    
    inline void split(int u ,double v ,int &x ,int &y){
        if(!u){x = y = 0 ; return ;}
        if(val[u] <= v) {
            x = u ;
            split(rs[x] ,v ,rs[x] ,y);
        } else {
            y = u ;
            split(ls[y] ,v ,x ,ls[y]);
        }
        pushup(u);
    } inline int merge(int x ,int y){
        if(!x || !y) return x | y;
        if(pri[x] < pri[y]) {
            rs[x] = merge(rs[x] ,y);
            pushup(x);
            return x;
        } else {
            ls[y] = merge(x ,ls[y]);
            pushup(y);
            return y ;
        }
    }

    inline int get_k(int u ,int rk){
        int t = sz[ls[u]];
        if(rk <= t) return get_k(ls[u] ,rk);
        if(rk <= t + cnt[u]) return u;
        return get_k(rs[u] ,rk - t - cnt[u]);
    }
    inline void insert(double v ,int sums){
        int x ,y ,z = newnode(v ,sums);
        
        split(rt ,v ,x ,y);
        
        rt = merge(merge(x ,z) ,y);

    } inline void getans(double p){
        double res = p;

        if(!sz[rt]){
            printf("%.8lf\n" ,p);
            return ;
        }
        
        double mid = val[get_k(rt ,(int)(sz[rt] + 1) / 2)];
        
        int x ,y;
        split(rt ,mid ,x ,y);

        res += mid * sz[x] - sum[x] + sum[y] - mid * sz[y] ;

        printf("%.8lf\n" ,res);

        rt = merge(x ,y);

        return ; 
    }
    
} tr;

namespace lolcrying {

    signed main(){
        srand(time(NULL));
        
        n = read() ; double p = 0;
        up(i ,1 ,n) scanf("%lf\n" ,a + i);
        up(i ,1 ,n) scanf("%lf\n" ,b + i);

        up(i ,1 ,n){
            
            if(a[i] < 0) a[i] = -a[i] ,b[i] = -b[i];
            // |a[i]| * |x + b[i] / a[i]| = |a[i]| * |x - (-b[i] / a[i])|

            if(!a[i]) p += fabs(b[i]);
            else {
                double v = -b[i] * 1.0 / a[i];

                tr.insert(v ,a[i]);

            }

            tr.getans(p);
        }
    	return 0 ;
	}

}
```
