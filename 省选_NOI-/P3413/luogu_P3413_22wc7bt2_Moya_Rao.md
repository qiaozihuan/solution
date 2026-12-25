致敬我的第一道不看题解切的紫题，~~但是我严重怀疑这题没有紫的难度。~~

推荐阅读 <https://www.luogu.com.cn/article/75myvs46>，我的数位 DP 博客。也许能够更好地帮助你理解我的做法。

显然，如果直接去判断是否存在长度 $\ge 2$ 的回文串是不可行的，这样记录起来未免过于麻烦。

那么考虑转化一下。注意到如果一个回文串的长度为奇数，那么其显然其包含一个长度为 $3$ 的回文串，形如 $\text{aba}$；反过来，如果一个回文串的长度为偶数，那么其显然包含一个长度为 $2$ 的回文串，形如 $\text{aa}$。

那么维护起来就方便多了，我们只需要考虑连续的三个数字是多少就好了。

显然数位 DP，定义 $dp_{i,x,y,s,u,k}$ 表示当前考虑到第 $i$ 位，上下界标记是 $x$ 和 $y$，$s$ 表示当前是否已经出现过回文串，$u$ 表示上一位的数字，而 $k$ 表示当前这一位的数字。

转移，我采取的是扩散型。

首先 $i,x,y,s,u,k$ 都要枚举，然后还得枚举新一轮的数字 $j$（当然，范围要根据 $L$ 和 $R$ 已经当前的上下界标记 $x$ 和 $y$ 对应算出来）。

可以很轻松地计算出新的 $x$ 和 $y$，而新的 $s$ 也只需要根据原 $s$，以及 $u,k,j$ 相互之间的关系得出。那么转移式就是 `dp[i+1][nx][ny][ns][k][j]+=dp[i][x][y][s][u][k]` 了（其中 $nx,ny,ns$ 分别代表新的 $x,y,s$）。当然，要记得取模。

但是这样你却发现过不了样例！这是为什么呢？仔细一分析，原来是前导零搞的鬼。前导零不算入，肯定不能根据前导零判断回文呐！

怎么办呢？我这里采取了一个很智障的做法，首先把 $0 \sim 9$ 的所有数字全都 $+1$，变成 $1 \sim 10$，然后用 $0$ 来代表前导零。

转移的时候，求解新的 $s$ 时，就要注意判断一下了，它们的值如果为 $0$，那就万万不可计入统计！

这样的话，第一个样例确实顺利通过了，但是你又挂在第二个样例上了！为什么会发生这样的事情？因为，如果你枚举一个 $L$ 还处在前导零的位置，你会发现 $j$ 中既枚举到了前导零对应的 $0$，也枚举到了正常的 $0$！

这样可不行，一个位置怎么能出现两个 $0$ 的情况！显然，如果这里处在 $L$ 中的前导零位置，那就不应该枚举到正常的 $0$，而是直接跳过枚举 $1$。

如何解决？其实上很简单，在循环的时候，不是有一个地方 `j++` 吗。这里特殊判断一下，如果 $j=0$（表示 $j$ 当前代表前导零的 $0$），那么这一次就不是 `j++` 了，而是 `j+=2`。不过，在我的代码中，我使用了一个函数来处理。

那么这样你就会发现你通过了第二个样例，并顺利 AC！

最后贴一下我的~~丑陋无比的~~代码：

```cpp
#include<bits/stdc++.h>
#define LL long long
#define UInt unsigned int
#define ULL unsigned long long
#define LD long double
#define pii pair<int,int>
#define pLL pair<LL,LL>
#define fr first
#define se second
#define pb push_back
using namespace std;
const int N = 1005;
const LL Mod = 1e9+7;
string L,R;
LL n,Qian,dp[N][2][2][2][11][11],Ans;
LL read(){
    LL su=0,pp=1;char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')pp=-1;ch=getchar();}
    while(ch>='0'&&ch<='9'){su=su*10+ch-'0';ch=getchar();}
    return su*pp;
}
void UP(int &x){if(x==0)x++;x++;return;}
int main(){
    cin>>L>>R;//输入
    Qian=R.size()-L.size();//计算有多少个前导零
    for(char &u:L)u=(char)(u+1);//处理
    for(char &u:R)u=(char)(u+1);//处理
    while(L.size()<R.size())L="0"+L;//补全前导零
    memset(dp,0,sizeof(dp));//清空 DP 数组
    dp[0][0][0][0][0][0]=1;//给定初值
    n=R.size();//计算数字的位数
    for(int i=0;i<n;i++)for(int x=0;x<2;x++)//枚举
    for(int y=0;y<2;y++)for(int s=0;s<2;s++)//枚举
    for(int u=0;u<=10;u++)for(int k=0;k<=10;k++)//枚举
    for(int j=(x?1:L[i]-'0');j<=(y?10:R[i]-'0');UP(j)){//枚举
        int nx=(x||(j>(L[i]-'0')));//计算 new_x
        int ny=(y||(j<(R[i]-'0')));//计算 new_y
        int ns=s;if(u&&j&&u==j)ns=1;if(k&&j&&k==j)ns=1;//计算 new_s
        dp[i+1][nx][ny][ns][k][j]+=dp[i][x][y][s][u][k];//转移
        dp[i+1][nx][ny][ns][k][j]%=Mod;
    }
    Ans=0;//清零 Ans
    for(int x=0;x<2;x++)for(int y=0;y<2;y++)
        for(int u=1;u<=10;u++)for(int k=1;k<=10;k++)
            Ans=(Ans+dp[n][x][y][1][u][k])%Mod;//累加答案
    cout<<Ans<<"\n";//输出答案
    return 0;
}
```

如果本篇题解对你有帮助的话，还麻烦你点一个小小的赞，真是太感谢啦！
