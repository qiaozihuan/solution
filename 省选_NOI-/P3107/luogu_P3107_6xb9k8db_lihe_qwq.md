首先，这是一道数位 dp 题，其次，这是一篇数位 dp 的题解，所以，不会数位 dp 的童鞋请移步这里[板子](https://www.luogu.com.cn/problem/P2602)。

这题与板子唯一的不同在于，板子是统计每一种数字的出现次数，而这题是统计有多少个数，其一半及以上的数位上的数字是相同的。

考虑在板子记录 $sum1$ 表示已填的钦定数字数量的基础上多记录一维 $sum2$ 表示已填的非钦定数字的数量，则填满时若 $sum1\geq sum2$ 则该数字是合法的。

同时我们发现像 $2233$ 这类数字会在钦定数字 $2$ 与 $3$ 时会被重复计算贡献，所以我们还需要减掉一次重复计算的贡献，这里我用的是只填前导零与钦定的两位数字，再跑一次 dp 的办法来解决。

细节很多这里不再赘述了，代码实现如下。

```c++
#include<bits/stdc++.h>
using namespace std;
inline int read()
{
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9')
    {
        if(ch=='-')
            f=-1;
        ch=getchar();
    }
    while(ch>='0' && ch<='9')
        x=x*10+ch-'0',ch=getchar();
    return x*f;
}
#define int long long
const int N=2e6+10;
int a,b,f[20][20][20][2][2],g[20][20][20][2][2],num[N],ans;
int dfs(int len,int sum1,int sum2,bool f1,bool zero,int d)
{
    if(len==0)
        return f[len][sum1][sum2][f1][zero]=(!zero&&sum1>=sum2);//只填前导零不能返回1
    if(f[len][sum1][sum2][f1][zero]!=-1)   return f[len][sum1][sum2][f1][zero];
    int res=0;
    for(int i=0;i<=9;i++)
    {
        if(!f1&&i>num[len]) break;
        if(zero&&i==0)
            res+=dfs(len-1,sum1,sum2,f1||(i<num[len]),zero&&(i==0),d);//前导零即不记录在sum1中也不记录在sum2中
        else
            res+=dfs(len-1,sum1+(i==d),sum2+(i!=d),f1||(i<num[len]),zero&&(i==0),d);
    }
    return f[len][sum1][sum2][f1][zero]=res;
}


int lp[5];
int Dfs(int len,int sum1,int sum2,bool f1,bool zero,int d)
{
    if(len==0)
        return g[len][sum1][sum2][f1][zero]=(!zero&&sum1==sum2);
    if(g[len][sum1][sum2][f1][zero]!=-1)   return g[len][sum1][sum2][f1][zero];
    int res=0;
    int l=(zero?0:1);//若钦定填的两个数中已经有了0那么就需要特判，否则会算重
    if(d==0)    l=1;
    for(int i=l;i<=2;i++)
    {
        if(!f1&&lp[i]>num[len]) break;
        if(zero&&lp[i]==0)
            res+=Dfs(len-1,sum1,sum2,f1||(lp[i]<num[len]),zero&&(lp[i]==0),d);
        else
            res+=Dfs(len-1,sum1+(lp[i]==d),sum2+(lp[i]!=d),f1||(lp[i]<num[len]),zero&&(lp[i]==0),d);
    }
    return g[len][sum1][sum2][f1][zero]=res;
}
int solve(int x,int id)
{
    int len=0;
    while(x)
    {
        num[++len]=x%10;
        x/=10;
    }
    memset(f,-1,sizeof(f));
    int res=0;//res记录对i而言，填另一个大于i的数字算重的数量
    for(int i=id+1;i<=9;i++)
    {
        lp[1]=id,lp[2]=i;
        memset(g,-1,sizeof(g));
        res+=Dfs(len,0,0,0,1,id);
    }
    return dfs(len,0,0,0,1,id)-res;
}
signed main()
{
    scanf("%lld%lld",&a,&b);
    for(int i=0;i<=9;i++)
        ans+=solve(b,i)-solve(a-1,i);
    printf("%lld",ans);
    return 0;
}
```
