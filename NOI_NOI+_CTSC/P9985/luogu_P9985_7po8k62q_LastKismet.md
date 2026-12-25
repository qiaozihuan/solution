最后的调度方案可以描述为若干时间段 $[l,r]$ 交错表示左向和右向列车此刻行驶。满足 $l_{i+1}=r_i+T$。列车 $i$ 产生的代价为首个 $l\ge i$ 的同色段 $l-t_i$。

易知有效的时间段划分方案满足，每个段右端点必然为其颜色某个 $t_i$ 加上若干个 $T$。为某个 $t_i$ 是因为通常情况下如果右端点超出去了那往回挪到这个 $t_i$ 不劣，加若干个 $T$ 是因为可能上一个段太近挪不回来所以表现为上一个段末尾加 $T$。

考虑摈弃时间轴，维护两个站的列车序列，分别将 $t$ 按序记为 $a,b$ 两数组。

考虑一个 DP $f(i,j,0/1)$ 表示现在已经送出了 $a$ 站前 $i$ 车与 $b$ 站前 $j$ 车，当前是 $a/b$ 站出发段，仍需多少时间。转移是容易的，以 $a$ 为例，不结束段有 $f(i,j,0)\gets f(i+1,j,0)$，结束本段，若 $b_{j+1}\ge a_i+T$ 则直接 $f(i,j,0)\gets f(i,j+1,1)$。

但若 $b_{j+1}<a_i+T$ 我们就需要考虑直接加 $T$ 的方案，这一步直接模拟，显然加 $T$ 次数不超过 $n$ 因为每次加都说明对方有点被包含其中。这样单次转移就达到了 $O(n)$，复杂度 $O(n^3)$。

考虑优化，你发现对于一个点 $i$，它的跳 $T$ 过程是一定的，故而你可以只跑一遍最后一个合法的 $b_k<a_i+T$ 的 $k$，往前依次增添贡献即可。复杂度 $O(n^2)$。

```cpp
const int N=5005;

int n[2];ll t;
ll a[2][N];
ll f[N][N][2];
int tp[2][N];ll tv[2][N];

il ll solve(int k,int i,int j){
    ll res=INF,sum=0,tim=a[k][k?j:i];
    while(1){
        if(k){
            while(j<n[k]&&a[k][j+1]<=tim)sum+=tim-a[k][++j];
            if(i==n[0]&&j==n[1]){chmin(res,sum);break;}
            if(j<n[k])chmin(res,sum+f[i][j+1][k]);
            if(i<n[k^1]){
                if(a[k^1][i+1]>=tim+t){chmin(res,sum+f[i+1][j][k^1]);break;}
                else k^=1,tim+=t;
            }else break;
        }else{
            while(i<n[k]&&a[k][i+1]<=tim)sum+=tim-a[k][++i];
            if(i==n[0]&&j==n[1]){chmin(res,sum);break;}
            if(i<n[k])chmin(res,sum+f[i+1][j][k]);
            if(j<n[k^1]){
                if(a[k^1][j+1]>=tim+t){chmin(res,sum+f[i][j+1][k^1]);break;}
                else k^=1,tim+=t;
            }else break;
        }
    }return res;
}

void INIT(){}
void MAIN(){
    int nn;read(nn,t);
    rep(i,1,nn){char ch;ll v;read(ch,v);a[ch=='B'][++n[ch=='B']]=v;}
    rep(k,0,1)sort(a[k]+1,a[k]+1+n[k]);
    a[0][0]=a[1][0]=-t;
    per(i,n[0],0)per(j,n[1],0)rep(k,0,1){
        if(i==n[0]&&j==n[1])continue;
        f[i][j][k]=INF;
        if(k&&a[k][j]<a[k^1][i]+t||!k&&a[k][i]<a[k^1][j]+t)continue;
        if(k){
            if(j<n[k])chmin(f[i][j][k],f[i][j+1][k]);
            if(i<n[k^1]){
                if(a[k^1][i+1]>=a[k][j]+t)chmin(f[i][j][k],f[i+1][j][k^1]);
                else tp[k][j]?(tv[k][j]+=a[k][j]+t-a[k^1][i+1]):(tp[k][j]=1,tv[k][j]=solve(k,i,j)),chmin(f[i][j][k],tv[k][j]);
            }
        }else{
            if(i<n[k])chmin(f[i][j][k],f[i+1][j][k]);
            if(j<n[k^1]){
                if(a[k^1][j+1]>=a[k][i]+t)chmin(f[i][j][k],f[i][j+1][k^1]);
                else tp[k][i]?(tv[k][i]+=a[k][i]+t-a[k^1][j+1]):(tp[k][i]=1,tv[k][i]=solve(k,i,j)),chmin(f[i][j][k],tv[k][i]);
            }
        }
    }
    f[n[0]+1][0][0]=f[0][n[1]+1][1]=0;
    put(min(f[1][0][0],f[0][1][1]));
}
```
