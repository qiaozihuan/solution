### 前言
学校模拟赛搬了这道题，在场上我这道题拿了零分，所以有了这篇题解。

### 题意
给你两个括号序列 $a,b$，每次操作可以将一串`()()()`变为`((()))`或者将一串`((()))`变成一串`()()()`，问最少操作多少次才能将 $a$ 变成 $b$？
### 特殊性质
考虑从特殊性质入手思考。特殊性质就是将 $a$ 变成一串`()()()`样子的序列。我们发现两边多余的括号是没有用的。就比如`((()()))()()`，最右边的两组括号没用。我们还发现，如果多组括号被一组括号嵌套在里面，我们只能将里面的所有括号变成`((()))`样子后再用一次操作将它们变成`()()()`。所以我们就会了特殊性质。我们可以通过递归等方法实现这一过程。
### 正解
特殊性质给我们启发：正解有没有可能是同样的策略，把 $a,b$ 都变成`()()()`呢？显然，这是不对的。但同样显然的，这个东西在一些情况下是正确的。对于两个括号序列，它们长度一样，且它们没有低一级的位置相同的合法括号序列，则我们只能把它们都变成`()()()`，这样是最优的。所以我们可以先预处理出每个左括号对应的右括号，再拿两个指针跳，跳到一样的位置就计算答案。具体实现不长，但细节很多，要注意递归范围和计算答案的方式，而且要注意`(...)`的答案计算。可以把同样的东西装到函数里。具体实现见代码。
### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
#define rep(i,a,b) for(int i=a;i<=b;i++)
using namespace std;
const int N=1e6+5;
int n,ra[N],rb[N];
string a,b;
int cal1(int *p,int l,int r);
int cal2(int *p,int l,int r);
int cal1(int *p,int l,int r){//变为((()))的次数
	if(l>r||l==r-1) return 0;
	if(p[l]==r) return cal1(p,l+1,r-1);
	else return cal2(p,l,r)+1;
}
int cal2(int *p,int l,int r){//变为()()()的次数
	if(l>r||l==r-1) return 0;
	if(p[l]!=r) return cal2(p,l,p[l])+cal2(p,p[l]+1,r);
	else return cal1(p,l+1,r-1)+1;
}
int solve(int l,int r){
	if(l>r) return 0;
//	cout<<"range:"<<l<<' '<<r<<'\n';
	int ans=0;
	int i=l,j=l;
	while(i<=r){
//		cout<<i<<' '<<j<<'\n';
		int pa=i,pb=i;
		while(1){
			if(pa<=pb) pa=ra[pa]+1;
			else pb=rb[pb]+1;
			if(pa==pb) break;
		}
		j=pa-1;
		if(ra[i]==j&&rb[i]==j) ans+=solve(i+1,j-1);
		else ans+=cal2(ra,i,j)+cal2(rb,i,j);
		i=j+1;
	}
	return ans;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>a>>b;
	stack<int>s;
	rep(i,0,n-1){
		if(a[i]=='(') s.push(i);
		else ra[s.top()]=i,s.pop();
	}
	rep(i,0,n-1){
		if(b[i]=='(') s.push(i);
		else rb[s.top()]=i,s.pop();
	}
//	rep(i,0,n-1) cout<<ra[i]<<' ';cout<<'\n';
//	rep(i,0,n-1) cout<<rb[i]<<' ';cout<<'\n';
	cout<<solve(0,n-1);
	return 0;
}
```
