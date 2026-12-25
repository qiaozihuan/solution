手玩一下发现，无解情况并不是常数种，那么先找一个有解的充要条件。容易发现 $x,y\in\{1,n\}$ 时两个排列均固定，与继续手玩可以发现似乎总可以有规律地调整使连通块个数减小。进一步分析或打表可以发现有解的充要条件是 $k\le n-\lceil\frac{|x-y|}{2}\rceil$，证明见 [Cybher](/user/557841) 的题解。

那么尝试在保持仍然满足充要条件（注意，这里要考虑 $x,y\in\{1,n\}$ 的情况）的情况下对要求进行一些简化。记初始时要解决的问题为问题 $(n,x,y,k)$。下面列出可以进行的一些转化，具体实现方式可以参考代码。

+ $(n,x,y,k)\to(n-1,x-1,y-1,k-1)$。
+ $(n,x,y,k)\to(n-1,x,y,k-1)$。
+ $(n,x,y,k)\to(n,y,x,k)$。
+ $(n,x,y,k)\to(n-1,x,y,k)$。
+ $(n,x,y,k)\to(n-1,x-1,y-1,k)$。
+ $(n,x,y,k)\to(n,n-x+1,n-y+1,k)$。

将上面的转化全都尽可能进行完全后，我们发现，必然可以使最终状态形如 $(n,n,2,k)$ 或 $(3,2,2,k)$。而这两种情况都有简单的构造方式。

::::info[参考代码]
```
#include<iostream>
#include<cstring>
using namespace std;
int t,n,a,b,m,d1[100010],d2[100010];
void qj(int n,int m,int a,int b){
	if(m>1 && min(a,b)>1+(max(a,b)==n) && max(a,b)>2){
		int l=min(m,min(min(a,b)-(max(a,b)==n),max(a,b)-1))-1;
		for(int i=n;i>n-l;i--){
			d1[i]=i;
			d2[i]=i;
		}
		qj(n-l,m-l,a-l,b-l);
	}
	else if(m>1 && min(a,b)<n-1 && max(a,b)<n-(min(a,b)==1)){
		int l=min(m-1,min(n-min(a,b)-1,n-max(a,b)-(min(a,b)==1)));
		for(int i=n;i>n-l;i--){
			d1[i]=n-i+1;
			d2[i]=n-i+1;
		}
		qj(n-l,m-l,a,b);
		for(int i=1;i<=n-l;i++){
			d1[i]+=l;
			d2[i]+=l;
		}
	}
	else if(min(a,n-a+1)>min(b,n-b+1)){
		qj(n,m,b,a);
		for(int i=1;i<=n;i++)
			swap(d1[i],d2[i]);
	}
	else if(min(n-a,n-b-1)>0){
		int l=min(n-a,n-b-1);
		for(int i=n;i>n-l;i--){
			d1[i]=n-i+1;
			d2[i]=n-i+2;
		}
		qj(n-l,m,a,b);
		for(int i=1;i<=n-l;i++){
			d1[i]+=l;
			if(d2[i]!=1)
				d2[i]+=l;
		}
	}
	else if(min(a,b-1)>1){
		int l=min(a,b-1)-1;
		for(int i=n;i>n-l;i--){
			d1[i]=i;
			d2[i]=i-1;
		}
		qj(n-l,m,a-l,b-l);
		for(int i=1;i<=n-l;i++)
			if(d2[i]==n-l)
				d2[i]+=l;
	}
	else if(a==1){
		qj(n,m,n-a+1,n-b+1);
		for(int i=1;i<=n;i++){
			d1[i]=n-d1[i]+1;
			d2[i]=n-d2[i]+1;
		}
	}
	else if(a==n && b==2){
		for(int i=1;i<=n;i++)
			d1[i]=i;
		d2[n/2-m+2]=1;
		for(int i=1,j=n;i<=n;i++)
			if(!d2[i])
				d2[i]=j--;
	}
	else{
		if(m==1){
			d1[1]=2;
			d1[2]=1;
			d1[3]=3;
		}
		if(m==2){
			d1[1]=3;
			d1[2]=1;
			d1[3]=2;
		}
		if(m==3){
			d1[1]=1;
			d1[2]=3;
			d1[3]=2;
		}
		d2[1]=1;
		d2[2]=3;
		d2[3]=2;
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>t;
	while(t--){
		cin>>n>>a>>b>>m;
		memset(d1,0,sizeof(d1));
		memset(d2,0,sizeof(d2));
		if((a==1 || a==n) && (b==1 || b==n)){
			if(a==b && m!=n || a!=b && m!=(n+1)/2){
				cout<<"NO\n";
				continue;
			}
			for(int i=1;i<=n;i++){
				if(a==1)
					d1[i]=n-i+1;
				else
					d1[i]=i;
				if(b==1)
					d2[i]=n-i+1;
				else
					d2[i]=i;
			}
		}
		else{
			if(max(a-b,b-a)>2*(n-m)){
				cout<<"NO\n";
				continue;
			}
			qj(n,m,a,b);
		}
		cout<<"YES\n";
		for(int i=1;i<=n;i++)
			cout<<d1[i]<<' ';
		cout<<'\n';
		for(int i=1;i<=n;i++)
			cout<<d2[i]<<' ';
        cout<<'\n';
	}
	return 0;
}
```
::::
