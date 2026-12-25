直接观察，我们一定不能在不知道 $P_i$ 的情况下成功购买它 $i$ 次，尝试求出每种价钱。发现我们并不能选到 $0$，因此考虑第一次选择花费 $P_0-1$。这样的好处是避免了选 $0$，又可以选到 $1$。但是买的话不会只买到 $1$，还可能买到比它便宜的。然后下一步我们就不能再选 $1$ 了，思考怎么样一定不会选到。

相信上过小学四年级的同学们一定知道，如果 $P_0>P_1>\dots>P_n$，第一次包含 $1$ 选到了 $k$ 个数，花费 $y$ 元，$x=\lfloor \frac{y}{k} \rfloor$ 一定小于 $P_1$，我们可以通过这个性质一直进行下去，得到一组等式，但是这又有什么用呢？

**老师：我们手玩一组样例，看看能发现什么性质？**

好的，我们手玩一下。

$n=5$

|$P_0$|$P_1$|$P_2$|$P_3$|$P_4$|
|:----:|:----:|:----:|:----:|:----:|
|$8$|$5$|$4$|$2$|$1$|

$0/1$ 代表是否购买

|次数|支付钱数|$0$|$1$|$2$|$3$|$4$|
|:--:|:-----:|:-:|:-:|:-:|:-:|:-:|
|第一次|$7$|$0$|$1$|$0$|$1$|$0$|
|第二次|$3$|$0$|$0$|$0$|$1$|$1$|
|第三次|$1$|$0$|$0$|$0$|$0$|$1$|

有点想高斯消元，不过最后一次一定可以解出来一个单独的价钱，直接代回去，一定能把每一个之前在方程中出现过的求出来。

小细节：没有出现过的可以类比买 $P_1$，若 $P_{i-1}$ 解出来，就花费 $P_{i-1}-1$ 让 $i$ 出现，求解就好。

代码实现：用递归码量少，又好写。判断是否能消元，就看返回数组的大小是否为 $1$，如果后面一个数不知道它的大小，就花费 $P_i-1$。

## Code

```cpp
#include<bits/stdc++.h>
#include <utility>
#include <vector>
std::pair<std::vector<int>, long long> transaction(long long M);
using namespace std;
const int N=105;
int cnt[N];
long long p[N];
void solve(int l,int r,long long v,pair<vector<int>,long long>k){
    for(int x:k.first)cnt[x]++;
    long long y=v-k.second;
    if(k.first.size()==1){
        p[l]=y;
        if(l!=r)solve(l+1,r,p[l]-1,transaction(p[l]-1));
    }
    else{
        while(k.first.back()>r)y-=p[k.first.back()],k.first.pop_back();
        int u=r;
        while(k.first.size()>1){
            long long nxv=y/k.first.size();
            pair<vector<int>,long long>res=transaction(nxv);
            solve(res.first[0],u,nxv,res);
            u=res.first[0]-1;
            while(k.first.back()>u)y-=p[k.first.back()],k.first.pop_back();
        }
        p[l]=y;
        if(l!=u)solve(l+1,u,p[l]-1,transaction(p[l]-1));
    }
}
void buy_souvenirs(int n, long long p0){
    p[0]=p0,solve(1,n-1,p0-1,transaction(p0-1));
    for(int i=1;i<n;i++)while(cnt[i]<i)transaction(p[i]),cnt[i]++;
}
```
