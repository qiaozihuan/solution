# Solution
题意：求所有子序列的 $\text{lcm}$ 之和模 $p$ 的结果。

以下 $V$ 表示值域，即 $V = \max_{i = 1}^n s_i$

记 $L = \text{LCM}(s_1,s_2,s_3,...,s_n)$。
## $O(n^2L^2)$


设 $f_{i,x}$ 表示：考虑所有以第 $i$ 项为结尾的子序列中，$\text{lcm}$ 为 $x$ 的子序列有几个。

初始状态：$\forall i\in [1,n],f_{i,s_i} = 1$。


转移：考虑除掉 $i$ 后，以什么结尾。

$$f_{i,x} = \sum_{j = 1}^{i-1} \sum_{\text{lcm}(y,s_i) = x} f_{j,y}$$

那么：

$$Ans = 1 + \sum_{i = 1}^n \sum_{j = 1}^{L} j f_{i,j}$$

加 $1$ 是因为没有算空集的答案。
## $O(n^2 L)$

考虑把上述 DP 改为转出的形式。

考虑 $f_{i,x}$ 能更新哪些 $f_{j,y}$。

显然，可以更新：$\forall j \in [i+1,n],f_{j,\text{lcm}(s_j,x)}$。

::::info[Code] 
```cpp
for(int i = 1;i<=n;++i) cin >> s[i],L = lcm(L,s[i]);
for(int i = 1;i<=n;++i) f[i].resize(L+5),f[i][s[i]] = 1;
for(int i = 1;i<n;++i)
    for(int x = 1;x<=L;++x)
        for(int j = i+1;j<=n;++j){
            int y = lcm(x,s[j]);
            if(y>L) continue;
            f[j][y] = (f[j][y] + f[i][x]) % P;
        }
ll ans = 1;
for(int i = 1;i<=n;++i)
    for(ll x = 1;x<=L;++x)
        ans += f[i][x] * x,ans %= P;
cout << ans ;
```
::::

## $O(VL)$

因为 $V$ 远远小于 $n$，考虑令时间复杂度与 $V$ 有关。

首先，构造 $cnt_x = \sum_{i = 1}^n [s_i = x]$。

然后，我们发现：打乱 $s$ 的顺序后，答案不变，因为 $\text{lcm}$ 与顺序无关。

所以我们可以把 $s$ 按照从小到大排序。

用 $f_{x,y}$，表示我考虑 $[1,x]$ 的数作为子序列，$\text{lcm} = y$ 的方案数。

考虑转出：  
令 $a = \text{lcm}(x+1,y)$。

然后，考虑 $x+1$ 选/不选。

- 选：  
  首先要 $a \le L$ 这种情况才成立。  
  转移：$f_{x+1,a} \leftarrow f_{x+1,a} +f_{x,y}(2^{cnt_{x+1}}-1)$。  
  $2^{cnt_{x+1}}-1$ 是 $x+1$ 至少选一个的方案数，即：
  $$\sum_{i = 1}^{cnt} C_{cnt}^i = 2^{cnt} - 1$$
- 不选：
  很简单，$\text{lcm}$ 不变就行了。  
  转移：$f_{x+1,y} \leftarrow f_{x+1,y} + f_{x,y}$。

那么，答案（注意不要漏空集）：
$$Ans = 1 + \sum_{y = 1}^L f_{V,y}$$

初始状态：$\forall x \in [1,V],f_{x,x} = 2^{cnt_x} - 1$，即每个数至少选一个的方案数。

::::info[Code]

```cpp
ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
cin >> n >> P;
for(int i = 1;i<=n;++i){
    cin >> s[i],L = lcm(L,s[i]),V = max(V,s[i]);
    ++cnt[s[i]];
}
pw[0] = 1;
for(int i = 1;i<=n;++i) pw[i] = (pw[i-1] << 1) % P;
for(int i = 1;i<=V+1;++i) f[i].resize(L+5);
for(int x = 1;x<=V;++x) f[x][x] = pw[cnt[x]] - 1 + P;
for(int x = 1;x<V;++x)
    for(int y = 1;y<=L;++y){
            int b = lcm(x+1,y);
            f[x+1][y] = (f[x+1][y] + f[x][y]) % P;
            if(b<=L) f[x+1][b] += (pw[cnt[x+1]]-1+P) % P * f[x][y] % P,f[x+1][b] %= P;
        }
ll ans = 1;
for(int x = 1;x<=L;++x)
    ans += f[V][x] * x % P,ans %= P;
cout << ans ;
```

::::

## $O(V \prod_{P \in prime,P \le \sqrt{V}} \log_P V)$
定义：
$$t_P(n) = \max_{i = 0}^{+\infty} P^i | n $$

记：所有子序列的 $\text{lcm}$ 的取值的集合为 $S$。

我们观察一个子序列的 $\text{lcm}$ 本质在做什么，实际上就是对每个质因子 $t_P$ 取 $\max$。

然后，我们注意到：如果一个质数 $P$ 满足 $P > \sqrt{V}$，那么：$\forall x \in S,t_P(x) \le 1$。

下面设 $B = \sqrt{V}$。

把 $[1,V]$ 中的每个数按照其最大质因子从小到大排序，记这样排序后形成的序列为 $a$。    
然后，这样最大质因子相同的肯定是一段。  
记：此时处理到的段为 $[l,r]$，最大质因子为 $P$。  
若此时 $P \le B$，则 $P \leftarrow 1$，因为要防止答案多算。

然后，设 $f_{i,x,0/1}$ 表示：考虑排序后前 $i$ 个数，$\text{lcm}$ 的 $\le B$ 的质因子的积为 $x$，此时 $t_P = 0/1$ 的所有 $\frac{\text{lcm}}{x}$ 之和。

显然，此时：
$$Ans = \sum x(f_{V,x,0} + f_{V,x,1})$$

然后初始状态也很显然，就是什么都不选：$f_{0,1,0} = 1$。

注：以下的 $\text{lcm}(a,b)$ 表示除去 $a,b$ 各自除去自己 $> B$ 的质因子后，$a,b$ 的最小公倍数。

然后考虑段内的转移，即 $l \le i < r$ 时：  
还是考虑转出。
- 当 $[l,i]$ 中的数全部不选，然后 $a_{i+1}$ 也不选：此时 $\text{lcm}$ 不变，$f_{i+1,x,0} \leftarrow f_{i+1,x,0} + f_{i,x,0}$。
- 当 $[l,i]$ 中的数选了，此时 $t_P(\text{lcm})=  1$，然后 $i+1$ 不选，$\text{lcm}$ 不变：$f_{i+1,x,1} \leftarrow f_{i+1,x,1} + f_{i,x,1}$。
- 当 $[l,i]$ 中的数不选，$i+1$ 选了：$f_{i+1,\text{lcm}(a_{i+1},x),1} \leftarrow f_{i+1,\text{lcm}(a_{i+1},x),1} + f_{i,x,0} \times P \times (2^{cnt_{a_{i+1}}} - 1)$，乘 $P$ 是因为：$f_{i,x,0}$ 中的所有的 $\text{lcm}$ 都接上了 $P$ 这个质因数，所以总和要 $\times P$，然后 $2^{cnt}-1$ 见 $O(VL)$ 中的解释。
- $[l,i]$ 中有选的数，$i+1$ 也选了：$f_{i+1,\text{lcm}(a_{i+1},x),1} \leftarrow f_{i+1,\text{lcm}(a_{i+1},x),1} + f_{i,x,1} \times(2^{cnt_{a_{i+1}}} - 1)$，$2^{cnt}-1$ 见 $O(VL)$ 的解释。

然后考虑段与段之间的转移，即 $i = r$ 时。  
记下一段的最大质因子为 $P'$，处理方式同 $P$。

- 若 $[l,i]$ 不选，$i+1$ 不选：$f_{i+1,x,0} \leftarrow f_{i+1,x,0} + f_{i,x,0}$。
- 若 $[l,i]$ 选，$i+1$ 不选，$i+1$ 不选肯定没有 $P'$ 这个因子，所以：$f_{i+1,x,0} \leftarrow f_{i+1,x,0} + f_{i,x,1}$。
- 若 $[l,i]$ 不选，$i+1$ 选：$f_{i+1,\text{lcm}(a_{i+1},x),1} \leftarrow  f_{i+1,\text{lcm}(a_{i+1},x),1} + (2^{cnt_{a_{i+1}}}) f_{i,x,0} \times P'$，解释段的转移。
- $[l,i]$ 选了，$i+1$ 选：$f_{i+1,\text{lcm}(a_{i+1},x),1} \leftarrow f_{i+1,\text{lcm}(a_{i+1},x),1} + (2^{cnt_{a_{i+1}}}) f_{i,x,1} \times P'$，解释：因为在 $i = r$ 时一定没有出现 $P'$ 这个质因子，然后 $f_{i,x,1}$ 中的所有 $\text{lcm}$ 都接上的这个质因子，所以和要乘上这个质因子。

总结：

段内：
$$f_{i+1,x,0} \leftarrow f_{i+1,x,0} + f_{i,x,0} \\ f_{i+1,x,1} \leftarrow f_{i+1,x,1} + f_{i,x,1} \\ f_{i+1,\text{lcm}(a_{i+1},x),1} \leftarrow f_{i+1,\text{lcm}(a_{i+1},x),1} + (2^{cnt_{a_{i+1}}} - 1) (f_{i,x,1} + P f_{i,x,0})$$

段与段之间：

$$f_{i+1,x,0} \leftarrow f_{i+1,x,0} + f_{i,x,0} + f_{i,x,1} \\ f_{i+1,\text{lcm}(a_{i+1},x),1} \leftarrow f_{i+1,\text{lcm}(a_{i+1},x),1} + P'(2^{cnt_{a_{i+1}}} - 1) (f_{i,x,1} +  f_{i,x,0})$$

::::info[Code]
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 305;
unordered_map<ll,ll> M;
int n,tot,V;
ll val[20000];
inline ll lcm(ll x,ll y){return x / __gcd(x,y) * y;}
inline void init(void){
    for (int i2 = 1; i2 <= V; i2 *= 2)
    for (int i3 = 1; i3 <= V; i3 *= 3)
    for (int i5 = 1; i5 <= V; i5 *= 5)
    for (int i7 = 1; i7 <= V; i7 *= 7)
    for (int i11 = 1; i11 <= V; i11 *= 11)
    for (int i13 = 1; i13 <= V; i13 *= 13)
    for (int i17 = 1; i17 <= V; i17 *= 17){
        ll x = 1;
        if(2*2<=V) x*=i2;
        if(3*3<=V) x*=i3;
        if(5*5<=V) x*=i5;
        if(7*7<=V) x*=i7;
        if(11*11<=V) x*=i11;
        if(13*13<=V) x*=i13;
        if(17*17<=V) x*=i17;
        val[++tot] = x;
    }
    tot = unique(val+1,val+tot+1)-val-1;
    for(int i = 1;i<=tot;++i) M[val[i]] = i;
}
bool vis[N];
ll MxP[N],w[N];
inline void init2(void){
    for(int i = 1;i<=V;++i) MxP[i] = w[i] = 1;
    for(int i = 2;i<=V;++i){
        if(vis[i]) continue;
        for(int j = 1;i*j<=V;++j){
            vis[i*j] = 1;
            int pw = i,tmp = j;
            while(tmp % i == 0) pw *= i,tmp /= i;
            MxP[i*j] = i;
            if(i*i <= V) w[i*j] *= pw;
        }
    }
}
ll cnt[N],pw[300005],Mod,a[N];
ll f[N][20000][2];
inline bool cmp(int a,int b){return MxP[a] < MxP[b];}
int main(){
    //freopen("my.out","w",stdout);
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin >> n >> Mod;
    pw[0] = 1;
    for(int i = 1,x;i<=n;++i){
        cin >> x,++cnt[x],V = max(V,x);
        pw[i] = (pw[i-1] << 1) % Mod;
    }
    init();
    init2();
    //for(int i = 1;i<=V;++i) cout << val[i] << ' ';
    //cout << '\n';
    
    for(int i = 1;i<=V;++i) a[i] = i;
    
    sort(a+1,a+V+1,cmp);
    
    f[0][M[1]][0] = 1;
    
    for(int l = 0;l<=V;++l){
        int r = l;
        while(MxP[a[r+1]] == MxP[a[l]]) ++r;
        ll P = MxP[a[l]];P = P*P > V ? P : 1;
        for(int i = l;i<=r;++i){
            for(int j = 1;j<=tot;++j){
                ll x = val[j],y = M[lcm(x,w[a[i+1]])];
                if(i^r){
                    f[i+1][j][0] = (f[i+1][j][0] + f[i][j][0]) % Mod;
                    f[i+1][j][1] = (f[i+1][j][1] + f[i][j][1]) % Mod;
                    f[i+1][y][1] = (f[i+1][y][1] + (f[i][j][0]*P + f[i][j][1]) % Mod * (pw[cnt[a[i+1]]]-1) % Mod) % Mod;
                }else{
                    ll PP = MxP[a[i+1]];PP = PP*PP>V ? PP : 1;
                    f[i+1][j][0] = (f[i+1][j][0] + f[i][j][0] + f[i][j][1]) % Mod;
                    f[i+1][y][1] = (f[i+1][y][1] + (pw[cnt[a[i+1]]]-1) * PP % Mod * (f[i][j][0] + f[i][j][1])) % Mod;
                }
            }
        }
        //cout << l << ' ' << r << '\n';
        l = r;
    }
    ll ans = 0;
    for(int j = 1;j<=tot;++j)
        ans += (f[V][j][0] + f[V][j][1]) * (val[j] % Mod) % Mod;
        //cout <<  << ' ' << val[j] << '\n'; 
    cout << ans % Mod;
    return 0;
}

```
::::
