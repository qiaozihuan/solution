这道题没有部分分，所以想起来还是很困难的。

我们不妨先按照顺序思考以下四个具有启发性的部分。

由于我的做法 $n=64$，所以满分也就按照 $n \leq 64$ 来了。

::::info[subtask1]

$n \leq 64, k \leq 15$。

::::success[算法 $1$]
如果 $k \leq 15$，可以考虑构建一个菊花，其边权为 $2^0,2^1,\cdots,2^{29}$，总共需要 $31$ 个点，并且可以通过 $15$ 条路径拼出来。
::::

::::info[subtask2]

$n \leq 71, k \leq 5$。

::::success[算法 $2$]
考虑平衡点数与路径条数，可以想到 $8$ 进制拆分：因为 $8^{10} > 10^9$，考虑在菊花上构造如下边权：

  $$\begin{matrix}
    1 & 2 & 3 & 4 & 5 & 6 & 7 \\
    8 & 2 \times 8 & 3 \times 8 & 4 \times 8 & 5 \times 8 & 6 \times 8 & 7 \times 8 \\
    8^2 & 2 \times 8^2 & 3 \times 8^2 & 4 \times 8^2 & 5 \times 8^2 & 6 \times 8^2 & 7 \times 8^2 \\
    8^3 & \vdots & \vdots & \vdots & \vdots & \vdots & 7 \times 8^3 \\
    \vdots & \vdots & \vdots & \vdots & \vdots & \vdots & \vdots \\
    8^9 & 2 \times 8^9 & 3 \times 8^9 & 4 \times 8^9 & 5 \times 8^9 & 6 \times 8^9 & 7 \times 8^9 \\
    \end{matrix}$$
    
总共有 $70$ 个点，算上根节点总共有 $71$ 个点，达成了要求。
::::

::::info[subtask3]

$n \leq 64, k \leq 5, 1 \leq x_i \leq 333333334$。

::::success[算法 $3$]
可以发现 $8$ 进制只能做到 $66$ 个点，那么考虑 $7$ 进制会发生什么呢？

因为 $7^{9} < \frac{10^9+2}{3}$，但是 $9 \cdot 7^8 > \frac{10^9+2}{3}$，我们考虑对 $7^9$ 进行“扩域”。设矩阵第一行为数组 $a_0$，第二行为 $a_1$，以此类推。比如 $a_{i,j}$ 为矩阵第 $i$ 行第 $j$ 列的元素。

$$\begin{matrix}
    1 & 2 & 3 & 4 & 5 & 6  \\
    7 & 2 \times 7 & 3 \times 7 & 4 \times 7 & 5 \times 7 & 6 \times 7 \\
    7^2 & 2 \times 7^2 & 3 \times 7^2 & 4 \times 7^2 & 5 \times 7^2 & 6 \times 7^2 \\
    7^3 & \vdots & \vdots & \vdots & \vdots &  6 \times 7^3 \\
    \vdots & \vdots & \vdots & \vdots & \vdots & \vdots \\
    7^9 & 2 \times 7^9 & 3 \times 7^9 & 4 \times 7^9 & 5 \times 7^9 & 6 \times 7^9 & 7 \times 7^9 & 8 \times 7^9
    \end{matrix}$$

总共有 $62$ 个点，算上根节点总共有 $63$ 个，满足要求。

::::

::::info[subtask4]

$n \leq 64, k \leq 5, 1 \leq x_i \leq 10^9$。

::::success[算法 $4$]
考虑构建两个菊花图：

第一个菊花图连接数组 $a_0,a_1,\cdots,a_3$，第二个菊花图连接数组 $a_4,a_5,\cdots,a_{10}$，两个菊花图之间连接边权为 $166666667$ 的边。

考虑先表示出 $x \bmod 333333334$，然后最多剩余 $2$ 个 $333333334$，构造的时候考虑跨过两个菊花之间的配对就行，因为真正交换一个配对需要跨过中间 $2$ 次，所以边权是 $333333334/2=166666667$。

这样总共会有 $64$ 个点，总共最多 $5$ 条树上路径，满足要求。

::::

::::success[参考实现]
实现的时候如果一个菊花没有取满（比如 $a_0,a_1,a_2,a_3$ 这个菊花取了 $3$ 个点），可以把其根节点补上，这样方便配对。

偷懒使用了哈希表。

```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
using namespace std;
using namespace __gnu_pbds;
int n=64,cnt=2,pw[10],q,B=333333334;//点 1 和点 2 是特殊点
gp_hash_table<int,int> mp;
using Pii=pair<int,int>;
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cout<<n<<endl;
    pw[0]=1;
    for(int i=1;i<=9;i++)pw[i]=pw[i-1]*7;
    for(int i=0;i<=9;i++){
        for(int j=1;j<=6;j++){
            mp[pw[i]*j]=++cnt;
            cout<<((i>3)+1)<<" "<<cnt<<" "<<pw[i]*j<<endl;
        }
    }
    for(int i=7;i<=8;i++){
        mp[pw[9]*i]=++cnt;
        cout<<2<<" "<<cnt<<" "<<pw[9]*i<<endl;
    }
    cout<<1<<" "<<2<<" "<<B/2<<endl;
    cin>>q;
    while(q--){
        int x,ci=0;
        cin>>x;
        vector<int> pl,pr;
        vector<Pii> ans;
        ci=x/B;x%=B;
        for(int i=9;i>=0;i--){
            int num=x/pw[i];
            x%=pw[i];
            if(num){
                if(i>3)pr.push_back(mp[pw[i]*num]);
                else pl.push_back(mp[pw[i]*num]);
            }
        }
        while(pl.size()!=4)pl.push_back(1);
        while(pr.size()!=6)pr.push_back(2);
        for(int i=1;i<=ci;i++){
            ans.emplace_back(pl.back(),pr.back());
            pl.pop_back();pr.pop_back();
            ans.emplace_back(pl.back(),pr.back());
            pl.pop_back();pr.pop_back();
        }
        for(int i=0;i<pl.size();i+=2){
            if(pl[i]!=pl[i+1]){
                ans.emplace_back(pl[i],pl[i+1]);
            }
        }
        for(int i=0;i<pr.size();i+=2){
            if(pr[i]!=pr[i+1]){
                ans.emplace_back(pr[i],pr[i+1]);
            }
        }
        cout<<ans.size()<<endl;
        for(auto &i:ans){
            cout<<i.first<<" "<<i.second<<endl;
        }
    }
    return 0;
}
```

::::
