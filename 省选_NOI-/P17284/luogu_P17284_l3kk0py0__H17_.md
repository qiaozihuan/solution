## 前言

本题解不是官方题解，只是写题之后正常写的常规题解。

## 题目分析

首先**愚蠢**必须满足和是 $n$，下文都默认有这个基础，也就是默认所有考虑的序列的和都是 $n$。

看见这么奇怪的性质不妨打表一下，根据观察发现对于一个非 $0,1$ 的数的两边都是 $0$。我们称一个满足这个条件的序列是**不聪明的**。

**不聪明**看起来就是**愚蠢**的必要条件，但是不知道是不是很充分，那就再打一个表验证。把所有**不聪明**但是不**愚蠢**的序列拎出来观察。

你发现其中一个很典型的情况：$n-2,1,0$ 组成的序列。先研究一下这个情况为啥可能不太行。最终发现了一个结论：对于连续的至少两个 $1$，它们必须是再“原位”，也就是位于 $x,x+1$ 的两个 $1$ 左边和是 $x-1$，右边是 $n-x-1$。

之后就是不太困难的 DP 了。

状态随便想一下就知道可以是 $f_{i,j,0\sim 2}$ 表示前 $i$ 个数，和是 $j$，最后填的是 $0/1/?$。

然后可以做到 $O(n^3)$，瓶颈是类型 $2$ 的转移。

我想到一种可能的方法是跑 MTT 做加法卷积，是 $O(n^2 \log n)$ 的，显然我不会也未必能过。

考虑这个转移的形式 $f_{i,j,2}=\sum\limits_{k=0}^{j-2}f_{i-1,k,0}\times x_i^{j-k}$。注意到最后一项可以拆开，然后做前缀和就行了。

时间复杂度 $O(n^2+\log p)$，其中 $p=10^9+7$。如果认为这是常数那就 $O(n^2)$。

## 代码

打表的代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=8001;
int n,a[N];
vector<string>able;
map<string,bool>mp;
void bfs(){
	string tmp=" ",ns;
	queue<string>q;
	for(int i=1;i<=n;i++)
		tmp+=(char)(1);
	q.push(tmp);
	mp[tmp]=1;
	while(!q.empty()){
		tmp=q.front();
		q.pop();
		able.push_back(tmp);
		for(int i=1;i<=n;i++){
			int lst=(i==1?0:tmp[i-1]),nxt=(i==n?0:tmp[i+1]);
			ns=tmp;
			ns[i]=lst+nxt+ns[i];
			if(i!=1)
				ns[i-1]=0;
			if(i!=n)
				ns[i+1]=0;
			if(!mp[ns]){
				mp[ns]=1;
				q.push(ns);
			}
		}
	}
	return;
}
string cur=" ";
vector<string>disable;
void dfs(int st,int left){
	if(st>n){
		if(left)
			return;
		if(mp[cur])
			return;
		for(int i=1;i<=n;i++){
			if(cur[i]>1){
				if(i!=1&&cur[i-1]||i!=n&&cur[i+1])
					return;
			}
		}
		disable.push_back(cur);
		return;
	}
	for(int i=0;i<=left;i++){
		cur.push_back(i);
		dfs(st+1,left-i);
		cur.pop_back();
	}
	return;
}
void output(string s){
	
		for(int i=1;i<=n;i++){
			cout<<(int)(s[i])<<" \n"[i==n];
		}
	return;
}
string program(){
	cin>>n;/*
	for(int i=1;i<=n;i++)
		cin>>a[i];*/
	bfs();
	dfs(1,n);
	sort(able.begin(),able.end(),[](string a,string b)->bool{
		string x=a,y=b;
		sort(a.begin()+1,a.end(),greater<char>()),sort(b.begin()+1,b.end(),greater<char>());
		return a!=b?a>b:x>y;
	});
	sort(disable.begin(),disable.end(),[](string a,string b)->bool{
		string x=a,y=b;
		sort(a.begin()+1,a.end(),greater<char>()),sort(b.begin()+1,b.end(),greater<char>());
		return a!=b?a>b:x>y;
	});
	cout<<able.size()<<'\n';
	for(auto s:able){output(s);
		for(int i=2,sum=s[1];i<=n;i++){
			sum+=s[i];
			if(s[i]==1&&s[i-1]==1){
				if(sum!=i){
					cout<<"**** "<<s<<'\n';
					break;
				}
			}
		}
	}
	cout<<'\n';
	cout<<disable.size()<<'\n';
	for(auto s:disable){output(s);
	int fl=0;
		for(int i=2,sum=s[1],fl=0;i<=n;i++){
			sum+=s[i];
			if(s[i]==1&&s[i-1]==1){
				if(sum!=i){
					fl=1;
					break;
				}
			}
					
		}if(fl){
		cout<<"**** ";
					output(s);}
	}
	return"H17";
}
string H17=program();
signed main(){
	return 0;
}
```

正解：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=8002,p=1e9+7;
int n,a[N],all=1,pre[N],suf[N],inva[N],f[N][3],tmp[N][3],g[N];
int qpow(int a,int b){
    int ret=1;
    a%=p;
    while(b){
        if(b&1)
            (ret*=a)%=p;
        (a*=a)%=p,b>>=1;
    }
    return ret;
}
int inv(int x){
    return qpow(x,p-2);
}
string program(){
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        if(a[i])
            (all*=a[i])%=p;
    }
    pre[0]=suf[n+1]=1,all=inv(all);
    for(int i=1;i<=n;i++)
        (pre[i]=pre[i-1]*(a[i]?a[i]:1))%=p;
    for(int i=n;i>=1;i--)
        (suf[i]=suf[i+1]*(a[i]?a[i]:1))%=p;
    for(int i=1;i<=n;i++)
        (inva[i]=all*(pre[i-1]*suf[i+1]%p))%=p;
    f[0][0]=1;
    for(int i=1;i<=n;i++){
        for(int j=0,k=1;j<=n;j++,(k*=inva[i])%=p)
            (g[j]=(j?g[j-1]:0)+f[j][0]*k)%=p;
        memcpy(tmp,f,sizeof(tmp)),memset(f,0,sizeof(f));
        for(int j=0,k=1;j<=n;j++,(k*=a[i])%=p){
            (f[j][0]=tmp[j][0]+tmp[j][1]+tmp[j][2])%=p;
            if(j>=1)
                (f[j][1]=(tmp[j-1][0]+tmp[j-1][1]*(i==j))*a[i])%=p;
            if(j>=2&&a[i])
                (f[j][2]=g[j-2]*k)%=p;
        }
    }
    print("{}",(f[n][0]+f[n][1]+f[n][2])%p);
    return"H17";
}
string H17=program();
signed main(){
    return 0;
}
```
