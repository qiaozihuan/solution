#### 题意简述
求出位数为 $N$ 的满足以下条件的数的个数。

- 数字中 $9$ 和 $6$ 的个数和为 $M$。

- 存在连续三位数字 $A,B,C$，满足 $A+B+C$ 或 $(A^2+B^2) \operatorname{mod} C$ 为 $9$ 或 $6$。
---
#### 题目分析
数位 DP。

考虑设 $dp_{pos,sum,last1,last2,last3,flag}$ 表示当前填到第 $pos$ 位，有 $sum$ 个 $6$ 和 $9$，前三个数字分别是 $last1,last2,last3$ 的情况下是否满足条件。

注意性质 $2$ 中的 $(A^2+B^2) \operatorname{mod} C =9$ 或 $6$，因为一位数除以一位数不可能等于 $9$，所以相当于只用判断余数为 $6$ 的情况。

**注意：因为本题数据很大，且没有取模，所以要用高精度**

---
#### AC Code
```cpp
#include<bits/stdc++.h>
#define arrout(a,n) rep(i,1,n)std::cout<<a[i]<<" "
#define arrin(a,n) rep(i,1,n)a[i]=read()
#define rep(i,x,n) for(int i=x;i<=n;i++)
#define dep(i,x,n) for(int i=x;i>=n;i--)
#define erg(i,x) for(int i=head[x];i;i=e[i].nex)
#define dbg(x) std::cout<<#x<<":"<<x<<" "
#define mem(a,x) memset(a,x,sizeof a)
#define all(x) x.begin(),x.end()
#define arrall(a,n) a+1,a+1+n
#define PII std::pair<int,int>
#define m_p std::make_pair
#define u_b upper_bound
#define l_b lower_bound
#define p_b push_back
#define CD const double
#define CI const int
#define il inline
#define ss second
#define ff first
#define itn int
int read() {
    char ch=getchar();
    int r=0,w=1;
    while(ch<'0'||ch>'9') w=ch=='-'?-1:w,ch=getchar();
    while(ch>='0'&&ch<='9') r=r*10+ch-'0',ch=getchar();
    return r*w;
}
struct huge {//高精度
    int a[15],len;
    huge(const int x=0) {
        mem(a,0);
        len=0;
        if(x) {
            len=1;
            a[1]=x;
        }
    }
    friend huge operator+(const huge& x,const huge& y) {
        huge ans(0);
        ans.len=std::max(x.len,y.len);
        rep(i,1,ans.len) {
            ans.a[i]+=x.a[i]+y.a[i];
            if(ans.a[i]>=10000) {
                ans.a[i]-=10000;
                ans.a[i+1]++;
            }
        }
        while(ans.a[ans.len+1]) {
            ans.len++;
        }
        return ans;
    }
    friend huge operator+=(huge& x,const huge& y) {
        x=x+y;
    }
};
void print(huge x) {
    if(!x.len) {
        putchar('0');
        return;
    }
    printf("%d",x.a[x.len]);
    dep(i,x.len-1,1) {
        printf("%04d",x.a[i]);
    }
}
CI N=1e5+5;
int n,m,a[50];
bool vis[55][55][10][10][2];//用来做记搜的标记
huge dp[55][55][10][10][2];
huge _0=0,_1=1;
huge dfs(int pos,int sum,int last1,int last2,bool flag1,int st) {
    if(pos>n) {
        if(sum>=m&&flag1&&!st) {//只有满足条件才返回1
            return _1;
        }
        return _0;
    }
    if(vis[pos][sum][last1][last2][flag1]&&!st) {
        return dp[pos][sum][last1][last2][flag1];
    }
    int down=0;
    huge ans=_0;
    if(pos==1) {
        down=1;
    }
    rep(i,down,9) {
        a[pos]=i;
        if(pos<3) {//last1,last2,last3不全不为-1
            ans=ans+dfs(pos+1,sum+(i==6||i==9),i,last1,0,st&&!i);
        } else {
            ans=ans+dfs(pos+1,sum+(i==6||i==9)/*记录6，9的个数*/,i,last1,flag1||((i+last1+last2)==9||(i+last1+last2)==6)||i&&(last2*last2+last1*last1)%i==6/*判断性质2*/,st&&!i);
        }
    }
    if(!st) {
        vis[pos][sum][last1][last2][flag1]=1;
        dp[pos][sum][last1][last2][flag1]=ans;
    }
    return ans;
}
huge solve(int x) {
    mem(dp,-1);
    return dfs(1,0,0,0,0,1);
}
signed main() {
    n=read(),m=read();
    print(solve(n));
    return 0;
}
```
