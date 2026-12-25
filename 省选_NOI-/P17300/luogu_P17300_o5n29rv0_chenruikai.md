## 解
考虑由集开始合成 $n$ 的过程。最后一步，在最少步数的情况下，一定有 $S={0,1,2,\dots,n-1}$。所以，要想合成 $n$，必先合成 $\forall x<n$。

考虑用上述过程求解合成 $n$ 的最少步数 $f(n)$。在合成 $S={0,1,2,\dots,n-1}$ 后进行一次 $\operatorname{mex}$ 就可以得到 $n$。故有：
$$
f(n)=1+\sum_{i=0}^{n-1}f(i)\\
f(n+1)=1+\sum_{i=0}^{n}f(i)\\
f(n+1)-f(n)=f(n)\\
f(n+1)=2f(n)
$$
由于 $f(0)=1$，所以有：
$$
f(n)=2^n
$$
定义**有效**：若数 $x$ 可以减少合成 $n$ 时的最少步数，则称 $x$ 有效，否则为**无效**。

显然，若 $x$ 有效，则意味着合成 $n$ 时可以少合成一个 $x$，减少的步数为 $f(x)=2^x$。

当 $x>n$ 时，$x$ 一定无效；当 $x=n$ 时，$x$ 只有在 $S={x}$ 时才有效；当 $x<n$ 时，需要分类讨论。

讨论 $x<n$ 时是否有效。假设需要合成 $n$，则最多需要 $n-1$ 一个。其余的 $n-1$ 在合成 $n$ 时用不上，即无效。同样，若 $n-1$ 没有，则最多需要两个 $n-2$，一个用于合成 $n-1$，一个用于使 $n-1$ 更上一层变成 $n$。

对于 $n-1$ 存在的情况，只需要一个 $n-2$ 用于使 $n-1$ 能变成 $n$ 就行，所以 $n-2$ 的需求就为一。

可以发现，$\forall x<n$ 若 $x$ 存在且有效（也就是需要的那些 $x$）则 $x-1$ 的需求数增加一，否则增加二。

这样一来，我们就可以方便的判断哪些数字有效（注意，数字是指单个数字，不是单个值），哪些无效。可以由 $n-1$ 开始一步步往下推需求数，判断有多少数字有效即可。

实际运算中，由于 $n$ 较大，一步步往下推有 $O(n)$ 的复杂度，会超时，故可以跳过中间大量不存在的数字，由大至小扫描 $S$，复杂度为 $O(len)$。

还需要注意特殊情况的判断和是否删去无效部分需要多一步，这里看代码。（就是这里，让我不断的打补丁！）
## CODE
```cpp
/*
compute valid
if valid{res -= 2 ** (n - 1) // for 0 , 1}
*/
#include <bits/stdc++.h>
using namespace std;

#define modn 998244353
#define maxn 500005
int csyy;
int len , input_len , cnt_equ;
long long num[maxn] , aim , res;
bool have_sub , have_allsma;
long long quick_power(int times);
long long compute_sub(void);
int main()
{
    // freopen("input.in" , "r" , stdin);
    // freopen("submit_output.out" , "w" , stdout);
    scanf("%d" , &csyy);
    while(csyy--)
    {
        scanf("%d%lld" , &input_len , &aim);
        len = 0 , cnt_equ = 0;
        have_sub = false;
        for(int i = 0;i < input_len;i++)
        {
            scanf("%lld" , num + len);
            if(num[len] > aim)have_sub = true;
            else if(num[len] == aim){cnt_equ++;have_sub = true;}
            else len++;
        }
        if(input_len == 1 && cnt_equ == 1){puts("0");continue;}
        if(aim == 0)
        {
            if(cnt_equ)puts("2");
            else puts("1");
            continue;
        }
        if(len == 0){printf("%lld\n" , quick_power(aim));continue;}
        sort(num , num + len);
        res = quick_power(aim) - compute_sub();
        // cout << "quick_power = " << quick_power(aim) << "\ncompute_sub = " << compute_sub() << endl;
        if(res < 0)res += modn;
        if(num[0])have_allsma = false;
        else
        {
            have_allsma = true;
            for(int i = 1;i < len;i++)
                if(num[i] - num[i - 1] > 1)
                    {have_allsma = false;break;}
            if(num[len - 1] != aim - 1)have_allsma = false;
        }
        if(have_sub && cnt_equ && have_allsma)res++;
        if(res >= modn)res -= modn;
        printf("%lld\n" , res);
    }
    return 0;
}
long long quick_power(int times)
{
    if(times < 0)return 1;
    long long res = 1 , rec = 2;
    for(;times;times >>= 1)
    {
        if(times & 1)res *= rec;
        rec *= rec;
        if(res >= modn)res %= modn;
        if(rec >= modn)rec %= modn;
    }
    return res;
}
long long compute_sub(void)
{
    long long lenof = 0;
    long long valid_cnt = 1;
    long long res = 0;
    int befnum = aim;
    num[len] = num[len - 1];
    for(int i = len - 1;i >= 0;i--)
    {
        if(num[i] == num[i + 1])lenof++;
        else
        {
            valid_cnt *= quick_power(befnum - num[i + 1] - 1);
            if(valid_cnt > maxn)valid_cnt = maxn;
            res += min(valid_cnt , lenof) * (quick_power(num[i + 1]));
            if(valid_cnt > lenof)valid_cnt += valid_cnt - lenof;
            lenof = 1;
            befnum = num[i + 1];
        }
    }
    valid_cnt *= quick_power(befnum - num[0] - 1);
    if(valid_cnt > maxn)valid_cnt = maxn;
    res += min(valid_cnt , lenof) * quick_power(num[0]);
    res %= modn;
    return res;
}
```
玥玥月月如今朝。
