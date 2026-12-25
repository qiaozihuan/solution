[题目传送门](https://www.luogu.com.cn/problem/P6707)

凭啥紫。

## 题目大意：

对一个序列维护四种操作：

1. 区间推平。
2. 区间加等差数列。
3. 单点插入。
4. 区间求和。

## 思路：

完完全全的板子套板子。

考虑分块，区间推平显然，区间加等差数列不就是[无聊的数列](https://www.luogu.com.cn/problem/P1438)吗，单点插入根号重构一下，区间求和显然。

好吧讲一下区间加等差数列，不难发现这个操作具有结合律和交换律，所以操作时记录当前项和公差，如果是整块直接加到懒标记上面，散块暴力。

  单点插入直接重构插入的块，每 $\sqrt n$ 次操作直接提出整个序列重新分块。

注意区间推平时要清空加等差数列的懒标记。

复杂度显然 $O(n \sqrt n)$。

::::info[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int ll
#define ll long long
inline int read()
{
	int x=0,f=1;char ch=getchar();
	while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}
	while (ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}
	return x*f;
}
void write(int x)
{
    if(x<0)putchar('-'),x=-x;
    if(x<10)putchar(x+'0');
    else write(x/10),putchar(x%10+'0');
}
const int INF=INT_MAX;
int n,q;
struct node{
	vector<int>a;
	int st,gc;
	int sum;
	int pus;
}k[4005];
int B=400;
int mqs=1;
void pushdown(int q){
	//cout<<q<<" "<<k[q].pus<<endl;
	if(k[q].pus!=INF){
		//cout<<"   !"<<endl;
		k[q].sum=0;
		for(int i=0;i<k[q].a.size();i++){
			k[q].a[i]=k[q].pus;
			k[q].sum+=k[q].a[i];
		}
		k[q].pus=INF;
	}
	if(!(k[q].st==0&&k[q].gc==0)){
		k[q].sum=0;
		int mq=k[q].st;
		for(int i=0;i<k[q].a.size();i++){
			k[q].a[i]+=mq;
			k[q].sum+=k[q].a[i];
			mq+=k[q].gc;
		}
		k[q].st=0;
		k[q].gc=0;
	}
}
void change(){
	int l=read(),r=read(),x=read();
	int s=1;
	for(int i=1;i<=mqs;i++){
		int ml=s,mr=s+k[i].a.size()-1;
		s+=k[i].a.size();
		if(l<=ml&&r>=mr){
			k[i].pus=x;
			k[i].sum=k[i].a.size()*x;
			k[i].st=0;
			k[i].gc=0;
		}
		else if(mr<l||ml>r) continue;
		else{
			pushdown(i);
			for(int j=0;j<k[i].a.size();j++){
				int mb=ml+j;
				if(l<=mb&&r>=mb){
					//cout<<"  1 "<<mb<<endl;
					k[i].sum-=k[i].a[j];
					k[i].a[j]=x;
					k[i].sum+=k[i].a[j];
				}
			}
		}
	}
}
void update(){
	int l=read(),r=read(),x=read();
	int mq=x;
	int s=1;
	for(int i=1;i<=mqs;i++){
		int ml=s,mr=s+k[i].a.size()-1;
		s+=k[i].a.size();
		if(l<=ml&&r>=mr){
			k[i].st+=mq;
			k[i].gc+=x;
			k[i].sum+=((mq+mq+((k[i].a.size()-1)*x))*k[i].a.size()/2);
			mq+=(k[i].a.size()*x);
		}
		else if(mr<l||ml>r) continue;
		else{
			pushdown(i);
			for(int j=0;j<k[i].a.size();j++){
				int mb=ml+j;
				if(l<=mb&&r>=mb){
					//cout<<"  2 "<<mb<<endl;
					k[i].sum-=k[i].a[j];
					k[i].a[j]+=mq;
					k[i].sum+=k[i].a[j];
					mq+=x;
				}
			}
		}
	}
}
void inset(){
	int c=read(),x=read();
	int s=1,flag=0;
	for(int i=1;i<=mqs;i++){
		int ml=s,mr=s+k[i].a.size()-1;
		if(ml<=c&&mr>=c){
			pushdown(i);
			auto u=k[i].a.begin();
			for(int j=0;j<k[i].a.size();j++){
				if(ml+j==c){
					k[i].sum+=x;
					k[i].a.insert(u,x);
					flag=1;
					break;
				}
				if(u!=k[i].a.end()) u++;
			}
			break;
		}
		s+=k[i].a.size();
	}
	if(flag==0){
		k[mqs].sum+=x;
		k[mqs].a.push_back(x);
	}
}
vector<int>ls;
void reset(){
	ls.clear();
	for(int i=1;i<=mqs;i++){
		pushdown(i);
		for(int j=0;j<k[i].a.size();j++) ls.push_back(k[i].a[j]);
		k[i].sum=0;
		k[i].gc=0;
		k[i].st=0;
		k[i].pus=INF;
		k[i].a.clear();
	}
	mqs=1;
	for(int i=0;i<ls.size();i++){
		int aa=ls[i];
		k[mqs].a.push_back(aa);
		k[mqs].sum+=aa;
		if(k[mqs].a.size()==B){
			mqs++;
			k[mqs].st=0;
			k[mqs].gc=0;
			k[mqs].sum=0;
			k[mqs].pus=INF;
		}
	}
}
int query(){
	int l=read(),r=read();
	int s=1,ans=0;
	for(int i=1;i<=mqs;i++){
		int ml=s,mr=s+k[i].a.size()-1;
		s+=k[i].a.size();
		if(l<=ml&&r>=mr) ans+=k[i].sum;
		else if(mr<l||ml>r) continue;
		else{
			pushdown(i);
			for(int j=0;j<k[i].a.size();j++){
				int mb=ml+j;
				if(l<=mb&&r>=mb){
					//cout<<"  3 "<<mb<<" "<<j<<' '<<k[i].a[j]<<endl;
					ans+=k[i].a[j];
				}
			}
		}
	}
	return ans;
}
signed main(){
	n=read();
	q=read();
	k[1].sum=0;
	k[1].gc=0;
	k[1].st=0;
	k[1].pus=INF;
	for(int i=1;i<=n;i++){
		int aa=read();
		k[mqs].a.push_back(aa);
		//cout<<"   "<<mqs<<' '<<i<<' '<<k[mqs].a.back()<<endl;
		k[mqs].sum+=aa;
		if(k[mqs].a.size()==B){
			mqs++;
			k[mqs].st=0;
			k[mqs].gc=0;
			k[mqs].sum=0;
			k[mqs].pus=INF;
		}
	}
	for(int i=1;i<=q;i++){
		int op=read();
		if(op==1){
			change();
		}
		else if(op==2){
			update();
		}
		else if(op==3){
			inset();
		}
		else if(op==4){
			cout<<query()<<endl;
		}
		if(i%500==0) reset();
	}
	return 0;
}
```

::::
