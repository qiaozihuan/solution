简单题，场上胡出来了，但是没看懂 std 在写什么？？？气哭了。

---

$n\le 18$ 把做法砸你脸上了已经，考虑 $O(2^n)$ 枚举一些东西。枚举什么呢，这个绝对值好烦啊有没有办法改一下呢。于是我们枚举每个式子是 $r_i-x_i$ 还是 $x_i-r_i$，显然写反了不会变优因为 $|r_i-x_i|=\max(r_i-x_i,x_i-r_i)$。

然后直接做的暴力是 $O(2^nnm)$ 的，显然根据式子的方向可以贪心决策每个点在这个题产生有益贡献的答案长什么样子，然后根据统计出来的结果贪心决定答案然后扫一遍算总贡献就搞定了。

然后你发现这个东西一脸不可过，虽然不知道 std 在狗叫什么但是容易看出瓶颈处最坏也只是 $O(2^nm)$。

如何优化？容易注意到其实很多点的方向并没有改，于是可以继承大部分的答案来减少扫描。这个时候均摊复杂度已经做到了 $O(2^nm)$ 了，不过更聪明的是上格雷码，于是甚至不用均摊。

---

上面在讨论的是什么？我不知道，我只是一个来做 CF1622E 的小菜鸡。

这个题可以一样的学习上面不知道在讨论什么的思路，$O(2^n)$ 枚举减法方向，格雷码维护变化信息，然后根据维护出来的信息做 $O(m)$ 的贪心。

贪心是不是要排序来着，不过你考虑到每个点的取值是 $[-n,n]$ 于是可以桶排。直接暴力重构然后桶排复杂度就是 $O(m)$ 的。

于是总共时间复杂度 $O(2^nm)$。衷心希望大家不要写出石山一样的代码。

然后我代码也还没写，明天去学校了写（

```cpp
#include<bits/stdc++.h>
using namespace std;
int x[25];
string s[25];
vector<int>v[25];
int a[305];
int b[305];
int main(){
    int n,m;
    cin>>n>>m;
    int flc=0;
    for(int i=1;i<=n;i++)
    cin>>x[i],flc-=x[i];
    for(int i=1;i<=n;i++){
        cin>>s[i];
        int tp=0;
        for(char c:s[i])
        if(c=='A')v[i].push_back(-1),a[tp++]++;
        else v[i].push_back(1),b[tp++]++;
    }
    int ans=flc;
    for(int i=0;i<m;i++)
    ans+=max(a[i],b[i]);
    int ret=0;
    for(int t=1;t<(1<<n);t++){
        for(int i=1;i<=n;i++)
        if((1<<(i-1))&(t^(t-1))){
            int tp=0;
            for(int j:v[i])
            if(t&(1<<(i-1))){
                if(j==-1)a[tp++]-=2;
                else b[tp++]-=2;
            }else{
                if(j==-1)a[tp++]+=2;
                else b[tp++]+=2;
            }
            if(t&(1<<(i-1)))flc+=x[i]*2;
            else flc-=x[i]*2;
        }
        int sum=flc;
        for(int i=0;i<m;i++)
        sum+=max(a[i],b[i]);
        if(ans<sum)
        ans=max(ans,sum),ret=t;
    }
    int t=(1<<n)-1;
    for(int i=1;i<=n;i++)
    if((1<<(i-1))&(t^ret)){
        int tp=0;
        for(int j:v[i])
        if(ret&(1<<(i-1))){
            if(j==-1)a[tp++]-=2;
            else b[tp++]-=2;
        }else{
            if(j==-1)a[tp++]+=2;
            else b[tp++]+=2;
        }
        if(ret&(1<<(i-1)))flc+=x[i]*2;
        else flc-=x[i]*2;
    }
    for(int i=0;i<m;i++)
    if(a[i]>=b[i])cout<<'A';
    else cout<<'B';
    return 0;
}
// 我们
// 跌跌撞撞 寻觅一个方向
// 忘却了 禁锢思绪 还在过往挣扎
// 追逐着月亮 模糊了面颊
// 不在意 明天是否还有太阳
// 回应了 深夜（邀约）电磁波的荡漾
// 即使这样 还是不能成为自己呀

// 也依然
// 忠实地跟随
// 鼓动的心跳

// 请不要
// 就这样将我
// 当作了笑话
```

---

题外话，其实我们伟大的 ccf 是爆了这个题的标的，这个做法比 std 的 $O(2^n(nm+m\log m))$ 牛来着。不要诋毁我们伟大的 ccf 了（）
