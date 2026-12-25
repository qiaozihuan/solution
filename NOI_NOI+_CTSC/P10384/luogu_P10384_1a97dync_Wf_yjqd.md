蓝，初中生物，应该算是秒了。

不过真的很难相信正解真就是这么个错误率的东西。。

------------

$\verb!AA!$ 和 $\verb!Aa!$ 表现不出区别，而 $\verb!aa!$ 可以。

如果已经有一个 $\verb!aa!$，只需要将剩下的每只都和她多次杂交。若存在某个子代为 $\verb!aa!$（显隐性），这只为 $\verb!Aa!$；否则为 $\verb!AA!$。

对于任意一个，若尝试 $k_1$ 次，错误率为 $\frac{1}{2^{k_1}}$（$\verb!Aa!$ 和 $\verb!aa!$ 生出 $\verb!Aa!$ 概率为 $\frac{1}{2}$）。

发现这种方式可以在限定杂交次数内达到很高的正确率，所以考虑在没有 $\verb!aa!$ 时造出一个。

那么我们需要两个 $\verb!Aa!$，他们生出 $\verb!aa!$ 的概率为 $\frac{1}{4}$。

我们枚举一只并假定他为 $\verb!Aa!$，最坏情况下只有她一只 $\verb!Aa!$，这时只能她和一只 $\verb!AA!$ 杂交生出 $\verb!Aa!$（概率 $\frac{1}{2}$），然后再两个 $\verb!Aa!$ 杂交。

整个过程后成功造出 $\verb!aa!$（可行的话）的概率高达 $\frac{1}{8}$。。

然而其他情况下，如果再假定另一只 $\verb!Aa!$，复杂度显然不行。

把上面过程中的 $\verb!AA!$ 改成除本身外任意一只，每花费两次杂交机会可以验证一次。

发现除本身外任意一只是相互的，所以我们每花费三次杂交机会可以验证两只各一次。

对于任意一只，验证 $k_2$ 次的错误率为 $\frac{7^{k_2}}{8^{k_2}}$。这个东西它要保证正确率需要花很多次数。

如果两只在 $k_2$ 次验证后任造不出 $\verb!aa!$，我们认定他俩都是 $\verb!AA!$ 和认定他俩无限次也造不出 $\verb!aa!$ 的错误率是相同的，也就是我们使用前者无负面影响。

这样用这种判断方式的就不需要再和造出的 $\verb!aa!$ 尝试了。

我们只需要控制两种方式操作数的最大值的和不超过 $4.5\times10^5$ 即可，解出 $k_1\le22.5,k_2\le15$。

最坏情况是找不到造出 $\verb!aa!$ 的方案，此时错误率为 $\frac{7^{15}}{8^{15}}\approx0.135$。

硬冲。

------------

我真的以为题面中的“可以尝试多交几发”是指运气很差才需要不止一发。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=2e4+26;
char query(int k);
void cross(int i, int j);
vector<string> guess(int n){
    vector<string> ans;
    int aa=0,jy[maxn],cnt=n;
    for(int i=1;i<=n;i++)
        if(jy[i]=(query(i)=='a'))
            aa=i;
    for(int i=1;i<=n&&!aa;i+=2){
        for(int j=0;j<15&&!aa;j++){
            cross(i,i+1);
            if(query(++cnt)=='a'){
                aa=cnt;
                break;
            }
            cross(i,cnt);
            if(query(++cnt)=='a'){
                aa=cnt;
                break;
            }
            cross(i+1,cnt-1);
            if(query(++cnt)=='a')
                aa=cnt;
        }
        if(!aa){
            ans.push_back("AA");
            ans.push_back("AA");
        }
    }
    for(int i=ans.size()+1,b=1;i<=n;i++,b=1)
        if(jy[i])
            ans.push_back("aa");
        else{
            for(int j=0;j<22;j++){
                cross(i,aa);
                if(query(++cnt)=='a'){
                    ans.push_back("Aa");
                    b=0;
                    break;
                }
            }
            if(b)
                ans.push_back("AA");
        }
    return ans;
}
```
