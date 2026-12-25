可爱的二分交互题。

场蓝失败，不嘻嘻。

本题解的实现方式是将部分二分写作 dfs，作用是相同的。

## Solution

首先我们先思考简单版怎么做。

由于两次必露鸡脚，我们先整体翻转一次，检查其是否全部翻过来了，如果全翻，那么下次翻转必定能确定这个有问题的灯在那个区间。如果没全翻，那么直接就确定下来了。

然后让那个有问题的灯露出鸡脚后，可通过二分来确定那个灯的位置。

### ez 版本 AC 代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
int T,n,x;
void work(int l,int r){cout<<"1 "<<l<<" "<<r<<endl;}
void ask(int l,int r){cout<<"2 "<<l<<' '<<r<<endl;cin>>x;}
void dfs(int l,int r,int opt){
	int mid=l+r>>1;
	if(l==r){
		cout<<"3 "<<l<<endl;
		return;
	} 
	ask(l,mid);
	if((opt==0&&x==1)||(opt==1&&x==mid-l)) dfs(l,mid,opt);
	else dfs(mid+1,r,opt);
}
int main(){
	cin>>T;
	while(T--){
		cin>>n;
		if(n==1){
			cout<<"3 1"<<endl;
			continue;
		}
		work(1,n);
		int mid=1+n>>1;
		ask(1,n);
		if(x==n){//第一种情况操作数：3+ceil(log2(500))=12
			work(1,n);
			ask(1,mid);
			if(x) dfs(1,mid,0);
			else dfs(mid+1,n,0);
		} 
		else{//第二种情况操作数：2+ceil(log2(500))=11
			ask(1,mid);
			if(x==mid-1) dfs(1,mid,1);
			else dfs(mid+1,n,1);
		}
	}
	return 0;
} 
```

现在在原本的基础上又加了一个，其实就是分类讨论复杂了点（好像不止？）。首先先翻转一次，如果全翻或刚好少两个，直接开始二分找他俩。如果只翻过来一个，这并不好玩，因为我们还要翻一次，虽然我们可以先找到一个，但是在翻转过后找另一个的时候会被之前的那一个干扰到（不知道那一个是开还是关），所以我们把之前的那一个是什么类型确定下来，接着再继续跑，特判掉之前的那一个干扰即可，代码实现细节较多。

操作次数的计算写在代码注释里了。

### 95pts 代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
int T,n,x,ans1,ans2;
bool flag;
void work(int l,int r){cout<<"1 "<<l<<" "<<r<<endl;}
void ask(int l,int r){cout<<"2 "<<l<<' '<<r<<endl;cin>>x;}
void dfs(int l,int r,int cnt,int opt,int pos=-1,int lit=0){
	if(!cnt) return; 
	if(l==r){
		if(!flag) ans1=l,flag=1;
		else ans2=r;
		return;
	} 
	int mid=l+r>>1;
	ask(l,mid);
	int tmp=x,lenl=mid-l+1,left,right;
	if(!opt){
		left=x;
		if(pos>=l&&pos<=mid) left-=lit;
	}
	else left=lenl-x;
	right=cnt-left;
	if(left) dfs(l,mid,left,opt,pos,lit);
	if(right) dfs(mid+1,r,right,opt,pos,lit);
}
int main(){
	cin>>T;
	while(T--){
		flag=ans1=ans2=0;
		cin>>n;
		if(n==2){
			cout<<"3 1 2"<<endl;
			continue;
		}
		work(1,n);
		int mid=1+n>>1;
		ask(1,n);
		if(x==n){//第一种情况操作数：2*ceil(log2(500))+3=21
			work(1,n);
			dfs(1,n,2,0);
		} 
		else if(x==n-2) dfs(1,n,2,1);//第二种情况操作数2*ceil(log2(500))+2=20
		else{//第三种情况操作数：2*ceil(log2(500))+2+2=22(超了)
			int mid=1+n>>1;
			dfs(1,n,1,1);
			work(1,n);
            ask(ans1,ans1);
			bool lit=x;
			ask(1,mid);//这次询问次数可以算进递归中成为一共9次
			int tmp=x-(ans1<=mid?lit:0);
			if(tmp) dfs(1,mid,tmp,0,ans1,lit);
			else dfs(mid+1,n,1-tmp,0,ans1,lit);
		}
		cout<<"3 "<<ans1<<" "<<ans2<<endl;
	}
	return 0;
} 
```

这里我们喜提 95pts，由于分够高，我考场直接撤了。。。

为什么会多出 $1$ 次操作呢？我们看到我们确定第一个坏掉的灯的类型时浪费了一次操作，要如何让其不浪费呢？很简单，我们已经知道了那个灯在哪，我们可以试着二分，二分第二个灯的位置，每一次询问都避开第一个灯所在的那个区间（这样就不会受到那个损坏灯泡的未知状态的干扰），在通过询问的结果正推或反推来缩小区间。

## AC code:

```cpp
#include <bits/stdc++.h>
using namespace std;
int T,n,x,ans1,ans2;
bool flag;
void work(int l,int r){cout<<"1 "<<l<<" "<<r<<endl;}
void ask(int l,int r){cout<<"2 "<<l<<' '<<r<<endl;cin>>x;}
void dfs(int l,int r,int cnt,int opt){
	if(!cnt) return; 
	if(l==r){
		if(!flag) ans1=l,flag=1;
		else ans2=r;
		return;
	} 
	int mid=l+r>>1;
	ask(l,mid);
    int tmp=x;
	if(!opt) dfs(l,mid,tmp,0),dfs(mid+1,r,cnt-tmp,0);
	else dfs(l,mid,mid-l+1-tmp,1),dfs(mid+1,r,cnt-(mid-l+1-tmp),1);
}
int find(int p){
	int l=1,r=n;
	while(l<r){
		int mid=l+r>>1;
		if(p<=mid){
			ask(mid+1,r);
			if(x) l=mid+1;
			else r=mid;
		}
		else{
			ask(l,mid);
			if(x) r=mid;
			else l=mid+1;
		}
	}
	return l;
}
int main(){
	cin>>T;
	while(T--){
		flag=ans1=ans2=0;
		cin>>n;
		if(n==2){
			cout<<"3 1 2"<<endl;
			continue;
		}
		work(1,n);
		int mid=1+n>>1;
		ask(1,n);
		if(x==n){//第一种情况操作数：2*ceil(log2(500))+3=21
			work(1,n);
			dfs(1,n,2,0);
		} 
		else if(x==n-2) dfs(1,n,2,1);//第二种情况操作数2*ceil(log2(500))+2=20
		else{//第三种情况操作数：2*ceil(log2(500))+2+1=21
			int mid=1+n>>1;
			dfs(1,n,1,1);
			work(1,n);
			ans2=find(ans1);
		}
		cout<<"3 "<<ans1<<" "<<ans2<<endl;
	}
	return 0;
} 
```

~~码字辛苦，给个赞再走吧 qwq。~~
