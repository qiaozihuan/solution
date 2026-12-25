# 声明
本题解重点详细解释排序，对于 DP 部分若不理解，请移步。
# 题意
题目清晰，不再赘述。

# 做法
对于括号序列，常见技巧就是将 ``(`` 视为正一，``)`` 视为负一。将一个串做一遍前缀和，可以压缩成三个参数 $(mi,sum,L)$ 分别表示前缀最小值，前缀和，长度。两个串合并后仍然**可能**成为一个合法串，当且仅当前面的串前缀和加上这个串前缀最小值大于等于零。

我们需要对于这些元素进行排序，这样才尽可能满足最优子结构，完成接下来的 DP。本题难点就在于排序，如果当前元素前缀和大于等于零，只需要按前缀最小值降序排序即可。因为这样取，对前面的负担显然最小，更加符合最优子结构，负数的情况比较困难，需要详细展开论述。
::::info[对于负数块排序的证明]
$$A=(mi_A,sum_A,L_A),B=(mi_B,sum_B,L_B)$$
假设现在串前缀和是 $x$。
1. 先 $A$ 后 $B$ 需要满足：
$$x+mi_A\geq 0$$
$$x+sum_A+mi_B \geq0$$
总而言之：
$$x\geq \max(-mi_A,-sum_A-mi_B)$$
2. 先 $B$ 后 $A$ 需要满足：
$$x+mi_B\geq 0$$
$$x+sum_B+mi_A \geq0$$
总而言之：
$$x\geq \max(-mi_B,-sum_B-mi_A)$$
设 $q_A$  $q_B$ 分别表示第一第二种情况的 $x$，考虑钦定 $q_A>q_B$ 的情况。
$$\max(-mi_A,-sum_A-mi_B)> \max(-mi_B,-sum_B-mi_A)$$
因为 $mi_A,mi_B < 0$，并且显然 $mi\leq sum$，显然可以知道：
$$-sum_A-mi_B>-mi_B,-sum_B-mi_A>-mi_A$$
所以必须从 $q_A$ 里面选 $-sum_A-mi_B$，否则一定矛盾，于是原式可以化简：
$$-sum_A-mi_B >  \max(-mi_B,-sum_B-mi_A)\geq-sum_B-mi_A$$
$$sum_B-mi_B > sum_A-mi_A$$
反之亦然，于是可得完整结论：
$$sum_A-mi_A < sum_B-mi_B \Leftrightarrow q_A>q_B$$
显然应该将 $sum-mi$ 更大的负块放前面。
::::
完成了排序，剩下的其实就是对于每个元素取或不取，这是个 01 背包类似物，经典的转移一下即可。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define F(i,a,b) for(int i=(a);i<=(b);i++)
#define DF(i,a,b) for(int i=(a);i>=(b);i--)
#define pt array<int,3>
const int N=305,B=90000,inf=-1e18;
int n,len,ans=0,f[N][N*N];
pt a[N];
string s;
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n;
	F(i,1,n){
		cin>>s;
		int l=s.size(),mi=0,sum=0;
		s=" "+s;len+=l;
		F(j,1,l){
			if(s[j]=='(')sum++;
			else sum--;
			mi=min(mi,sum);
		}
		a[i]={mi,sum,l};
	}
    sort(a+1,a+n+1,[](pt x,pt y){
        bool X=x[1]>=0,Y=y[1]>=0;
        if(X!=Y)return X>Y;
        if(X){
            if(x[0]!=y[0])return x[0]>y[0];
            return x[1]>y[1];
        }
        if(x[1]-x[0]!=y[1]-y[0])return x[1]-x[0]>y[1]-y[0];
        return x[1]>y[1];
    });
	F(i,1,n)F(j,0,len)f[i][j]=inf;
	if(a[1][0]>=0&&a[1][1]>=0)f[1][a[1][1]]=a[1][2];
	F(i,2,n){
		F(j,0,len){
            f[i][j]=max(f[i][j],f[i-1][j]);
			if(j+a[i][0]<0||j+a[i][1]<0||j+a[i][1]>len)continue;
			f[i][j+a[i][1]]=max(f[i][j+a[i][1]],f[i-1][j]+a[i][2]);
			if(a[i][0]>=0&&a[i][1]>=0&&j==0)f[i][a[i][1]]=max(f[i][a[i][1]],a[i][2]);
		}
	}
	F(i,1,n)ans=max(ans,f[i][0]);
	cout<<ans<<"\n";
	return 0;
}
```
# 声明
本题解 AI 只在证明部分提供一些规范性的帮助，本文保证人类贡献远大于 AI！
