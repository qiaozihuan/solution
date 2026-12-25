~~崩三花导时代前来考古（~~

## 整体思路

裸贪心。

分析一下题目：在每次女武神攻击的八种方式中，显然有一些方式是不优的：

* 分析一下每种攻击方式的伤害：闪避在和大招的附加效果相同的情况下，净伤害要小于大招，因而为保证伤害最大化，可直接将闪避这一方式排除掉不看。

* 对于 $n \leq 10000$ 的数据范围来说，显然攻击的主要伤害来自燃烧伤害（即使只叠燃烧层数，在叠超过 $12$ 层后，每格燃烧伤害必将大于攻击净伤害[~~所以女武神是打火机~~]），对于崩坏兽 boss 所受的燃烧伤害 $A$ ，与燃烧叠层 $f$ 和其走一格所用时间 $t$ 成正比。若总伤害占比中净伤害占比更高，我们考虑尽可能多的拿净伤害最高的大招；若燃烧伤害占比更高，我们可考虑拿增加 $f$ 或 $t$ 的技能和分支攻击。因而我们可以直接将爱酱的炸弹，奥托之光，律者之力三种混淆视听的方式排除掉不看。

* 对于读入的攻击力 $atk'$，因题目保证 $10 \mid atk'$，我们可以读入后预处理 $atk = atk'\div 10$。（下述 $atk$ 均为预处理后）。则剩余三种攻击方式可表述为：

  * 技能伤害 $8 \times atk$ ，效果令 $f + 1$ 。
  * 分支攻击伤害 $7 \times atk$ ，效果令 $t + 1$ 。
  * 大招伤害 $12 \times atk + f \times \ ( t + 5 )$ 。
  
* 因技能和分支攻击的效果叠层会影响大招伤害（~~你打游戏的时候不也是先叠 buff 再开大嘛~~），所以，我们应尽可能使用完所有技能和分支攻击次数后，再使用大招。

上述思路与其他篇题解基本类似，但在实现方面，本篇题解考虑使用时间和空间复杂度更优的贪心实现而非 DP。

在使用技能和分支攻击次数上，因技能和分支攻击效果权重都只能对应 $+1$ 。我们设技能和分支攻击共使用 $x$ 次，使用技能 $y$ 次，则使用分支攻击 $x - y$ 次，我们可用基本不等式推导易得:

$\text{当 } y = x-y \text{，即 } y = \frac{x}{2}  \text{ 时，} A = f \times t \text{ 取最大。}$

所以我们考虑令叠 buff 期间维护每次攻击后 $f$ 与 $t$ 之间差值尽可能小，且又因技能净伤害大于分支攻击净伤害、技能和分支攻击效果权重都只能对应 $+1$ ，我们考虑令每次**使用技能攻击后、使用分支攻击**，从而，我们可以写出以下代码：

```cpp
#include<stdio.h>
using namespace std;
inline unsigned long long read(){
    register long long x=0;register char ch=getchar_unlocked();
    while(ch<'0'||'9'<ch){ch=getchar_unlocked();}
    while('0'<=ch&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48),ch=getchar_unlocked();}
    return x;
}
const int N=1e4+5;
unsigned long long fire=0,time=1,ans,id=1145141;
inline unsigned long long max(unsigned long long x,unsigned long long y){
    return x>y?x:y;
}
inline unsigned long long min(unsigned long long x,unsigned long long y){
    return x<y?x:y;
}
signed main(){
    register int n=read(),i,j,k,kk,flag;
    register unsigned long long hp=read(),atk=read()/10,sum=0;
    for(i=0;i<n;++i){//i前为叠buff，i后全部为伤害最高的大
        fire=0,time=1,sum=flag=0;
        for(j=0;j<i;++j){
            if(!(j&1)) sum+=8*atk+fire*time*atk,++fire;
            else sum+=7*atk+fire*time*atk,++time;
             if(sum>=hp){
                id=min(id,j+1),flag=1;
                 break;
            }
        }
        if(sum+(n-i)*(12+fire*(time+5))*atk<hp) ans=max(ans,sum+(n-i)*(12+fire*(time+5))*atk);
        else id=min(id,i+(hp+((12+fire*(time+5))*atk-1-sum))/((12+fire*(time+5))*atk));
    }
    printf("%llu\n",id^1145141?id:ans);
    if(id^1145141) puts("Tech Otakus Save The World!");
    else puts("MiHoYo Was Destroyed!");
    return 0;
}
```

但是，此份代码只能收获 $85pts$ [link](https://www.luogu.com.cn/record/186144898)。

为什么会挂 $15pts$ 呢？我们在维护叠 buff 时只考虑到尽可能在叠buff区间时，燃烧伤害取最大。但是，在放大招期间，每次燃烧效果作用的 $A$ 实际上的时间乘区为 $t + 5$，换句话来说，**对时间乘区有作用效果的分支攻击的权重实际上被降低稀释了**，为保证取得伤害最大化，我们考虑令叠buff阶段的后部分阶段仅使用技能，从而使在大招阶段的时间乘区与燃烧叠层乘区尽可能相等，也就是说，我们在原代码的基础，多考虑一下将后**至多 $5$ 次分支攻击改为技能**，便可以极其优秀的时间空间复杂度通过此题，代码如下：

```cpp
#include<stdio.h>
using namespace std;
inline unsigned long long read(){
    register long long x=0;register char ch=getchar_unlocked();
    while(ch<'0'||'9'<ch){ch=getchar_unlocked();}
    while('0'<=ch&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48),ch=getchar_unlocked();}
    return x;
}
const int N=1e4+5;
unsigned long long fire=0,time=1,ans,id=1145141;
//爱酱，犹大，奥托，律者纯负面技，直接不考虑；闪避被大招完爆也不考虑
//技能->08atk与燃烧乘区叠层+1
//大招->12atk+5*当前燃烧乘区*时间乘区
//分支->07atk与时间乘区+1
inline unsigned long long max(unsigned long long x,unsigned long long y){
    return x>y?x:y;
}
inline unsigned long long min(unsigned long long x,unsigned long long y){
    return x<y?x:y;
}
signed main(){
    register int n=read(),i,j,k,kk,flag;
    register unsigned long long hp=read(),atk=read()/10,sum=0;//因数据保证atk能被10整除，每次攻击伤害乘区都为x/10,便可预先处理将atk/10,后直接乘乘区x
    for(i=0;i<n;++i){//i前为叠buff，i后全部为伤害最高的大
        fire=0,time=1,sum=flag=0;
        for(j=0;j<i;++j){
            if(!(j&1)) sum+=8*atk+fire*time*atk,++fire;
            else sum+=7*atk+fire*time*atk,++time;
             if(sum>=hp){
                id=min(id,j+1),flag=1;//在叠buff阶段便已经干掉boss，则此情况比不最优且boss定能被小于当前格子数的情况下被干掉
                 break;
            }
        }
        if(sum+(n-i)*(12+fire*(time+5))*atk<hp) ans=max(ans,sum+(n-i)*(12+fire*(time+5))*atk);
        else id=min(id,i+(hp+((12+fire*(time+5))*atk-1-sum))/((12+fire*(time+5))*atk));
        k=(n>>1)-1;
        while(k+6>(n>>1)){
            fire=0,time=1,sum=flag=0,kk=k;
            for(j=0;j<i;++j){
                if(!(j&1)||!kk) sum+=8*atk+fire*time*atk,++fire;
                else if(kk) sum+=7*atk+fire*time*atk,++time,--kk;
                 if(sum>=hp){
                    id=min(id,j+1),flag=1;
                     break;
                }
            }
            if(flag==1) break;
            if(sum+(n-i)*(12+fire*(time+5))*atk<hp) ans=max(ans,sum+(n-i)*(12+fire*(time+5))*atk);
            else id=min(id,i+(hp+((12+fire*(time+5))*atk-1-sum))/((12+fire*(time+5))*atk));
            --k;
        }
    }
    printf("%llu\n",id^1145141?id:ans);
    if(id^1145141) puts("Tech Otakus Save The World!");
    else puts("MiHoYo Was Destroyed!");
    return 0;
}
```
