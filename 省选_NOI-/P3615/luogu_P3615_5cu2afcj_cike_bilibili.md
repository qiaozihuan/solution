![](https://cdn.luogu.com.cn/upload/image_hosting/vn46skl6.png)

$O(n \log n)$ 无脑做法！

首先显然有单调性，考虑二分。

然后考虑最优情况，就是将最末尾的 $mid$ 的男的放到最开头一定最优。

考虑一下怎么暴力判一个串合法，就是每一个男的往后面匹配一个女的，看能否匹配完，但这样是错的，因为可能有前面一个遗留的女的可以匹配一个男的，感觉后效性很强。

我们考虑找一些性质使其变得好做，我们从一个循环节入手，分讨男女个数的关系对其影响。

具体的：

1. 男的个数多于女的个数

只有**第一次循环时**会有**女的**剩下，因为后面的都会和前面的男的匹配。

2. 男的个数少于等于女的个数

只有**最后一次循环时**会有**男的**剩下，原因同上。

这样一来，我们就把这个循环串拆成了第一次或最后一次循环加上一个**单个字符**的循环串。

我们把现在还有的串全部化成**单个字符**的循环串。

然后就简单匹配，记录有没有女的剩余即可，如果男的可以匹配完就是合法！

可能不够清楚，所以放个代码：

```cpp
#include<bits/stdc++.h>
#define int long long 
#define ll long long
#define ull unsigned long long
#define ui unsigned int
using namespace std;
namespace Yukina{
	inline int read(){
		int ans=0,w=1;
		char ch=getchar();
		while(ch<48||ch>57){
			if(ch=='-')w=-1;
			ch=getchar();
		}
		while(ch>=48&&ch<=57){
			ans=(ans<<1)+(ans<<3)+ch-48;
			ch=getchar();
		}
		return w*ans;
	}
	int n,m;
	string s[100005];
	string t[200005];
	int c[200005];
	int cnt[100005];
	int all[2];
	int p[100005][2];
	int q[200005][2];
	
	struct node{
		int opt,val;
	}b[1000005];
	
	int main(){
		n=read(),m=read();
		for(int i=1;i<=m;i++)cin>>s[i],cnt[i]=read();
		for(int i=1;i<=m;i++){
			for(int j=0;j<s[i].size();j++){
				if(s[i][j]=='M')++p[i][1];
				else ++p[i][0];
			}
			all[0]+=p[i][0]*cnt[i];
			all[1]+=p[i][1]*cnt[i];
		}
		int L=0,R=all[1];
		int ans=-1;
		while(L<=R){
			int mid=L+R>>1;
			for(int i=1;i<=200000;i++)t[i].clear(),c[i]=q[i][0]=q[i][1]=0;
			int top=0;
			if(mid)t[++top]="M",c[top]=mid;
			int C=all[1]-mid;//还需要收集这么多 1
			for(int i=1;i<=m;i++){
				if(!C){//只能选 F 
					if(p[i][0])t[++top]="F",c[top]=p[i][0]*cnt[i];
					continue;
				} 
				if(C>=p[i][1]*cnt[i]){//完全充裕 
					t[++top]=s[i],c[top]=cnt[i];
					C-=p[i][1]*cnt[i];
					continue;
				}
				int k=C/p[i][1];//完整的 k 轮
				if(k)t[++top]=s[i],c[top]=k;
				
				C%=p[i][1];
				++top;
				for(int j=0;j<s[i].size();j++){
					if(s[i][j]=='F')t[top]+='F';
					else if(C)t[top]+='M',--C;
				} 
				c[top]=1;
				if(!c[top])--top;
				
				t[++top]="F",c[top]=p[i][0]*(cnt[i]-k-1);//残余的只有 F 了 
				if(!c[top])--top;
			}
			//现在处理了新的样子 
			//接下来给他处理成单个的形式 
//			for(int i=1;i<=top;i++)cerr<<t[i]<<' '<<c[i]<<'\n';
			int tot=0;
			
			for(int i=1;i<=top;i++){
				for(int j=0;j<t[i].size();j++){
					if(t[i][j]=='M')++q[i][1];
					else ++q[i][0];
				}
				if(q[i][1]<=q[i][0]){//只有最后一次的 M 会保留 
					int c1=0,c0=0;
					for(int j=t[i].size()-1;j>=0;j--){
						if(t[i][j]=='M'){
							if(c0)--c0;
							else ++c1;
						}else ++c0;
					}
					b[++tot]={0,(q[i][0]-q[i][1])*(c[i]-1)+c0};
					b[++tot]={1,c1};
				}else{
					int c1=0,c0=0;
					for(int j=t[i].size()-1;j>=0;j--){//只有第一次的 F 保留 
						if(t[i][j]=='M'){
							if(c0)--c0;
							else ++c1;
						}else ++c0;
					}
					b[++tot]={0,c0};
					b[++tot]={1,c1+(q[i][1]-q[i][0])*(c[i]-1)};
				}
			}
			//处理成了单个形式
			int opt=0,rst=0;//有没有预留的 F,剩余的 M 
			for(int i=1;i<=tot;i++){
				if(!b[i].val)continue;
				if(b[i].opt==0){
					if(rst>=b[i].val)rst-=b[i].val;
					else b[i].val-=rst,rst=0,opt=(opt+b[i].val)%2;
				}else{
					if(opt)b[i].val--,opt=0;
					rst+=b[i].val;
				}
			} 
			if(!rst)ans=mid,R=mid-1;
			else L=mid+1;
		}
		cout<<ans<<'\n';
		return 0;
	}
}
signed main(){
	// freopen("mogul.in","r",stdin);
	// freopen("mogul.out","w",stdout);
	return Yukina::main();
} 
//33MB
/*
6
1
FFFMMMMMMFFF 1
*/
```
