# Square Pasture 方形草场
PZ：感谢题解的一楼大佬的题解提供的思路。
## 思路
   对于空集和只有一个点他本身的情况，肯定是能够满足的。我们最后统计答案时加上 $n+1$ 即可。
   
   那么对于其他的集合情况，因为两点确定一个正方形的大小。(本题已经说明了 $x,y$ 各不相同) 我们先考虑当正方形的边长为两点 $x$ 之差时，(考虑 $y$ 只需后续将 $x,y$ 交换即可)，上下移动正方形能够框住的不同集合。
  
  先将点排序 优先级 $x>y$。
  怎么上下移动正方形呢? 没有动态图真的是太难受了。
  
  我们想象一下，在一个正方形内的点，最远两个的距离肯定小于等于正方形的边长，而正方形外的点，最近两个的肯定大于正方形的边长。
  
  这个图看上去是没什么用的。
  ![](https://cdn.luogu.com.cn/upload/image_hosting/lq30jjag.png)
  
  ![](https://cdn.luogu.com.cn/upload/image_hosting/t9cnyqny.png) 
  
  那么我们根据上述讲的，确定两点为框架而构成的正方形中，只需要在他们的 $y$ 中找出可能的集合即可，需要注意以下几个点：
     
  1.   最下端的点和 $\max(y_{i},y_{j})$ 的距离应该 $\leq len$。 
  2.   最上端的点和 $\min(y_{i},y_{j})$ 的距离应该 $\leq len$。
  3.   $y_{r}-y{l}\leq len$ 并且 $y_{r+1}-y_{l-1}>len$。

 我们需要两个指针，来动态维护一个满足上述条件的区间。
 
 我们不需要被集合两个字束缚住了，我们确定了两点为一个框架后，能够出现的点肯定是确定的，那么在移动 $y$ 的指针是，如果出现了一对新的指针，那么不就相当于是出现了一个新的集合了吗？
 
 最后统计答案的时候要注意算重复的集合。什么是算重复的集合呢？详见下图。
 ![](https://cdn.luogu.com.cn/upload/image_hosting/hldqr59s.png)
  
  也就是说，当前左右指针的上界和下界都在边线上，那么在将 $y$ 为第一关键字排序后，也会枚举到这种情况，我们只需要加个特判 (详见代码)。
 ***
  由于代码实现需要诸多细节：此处我将阐述一些变量的意思以及作用。
  
- [ $l,r$ 为指针。]

- [ $maxl,minl,maxr,minr$ 分别表示下界和上界的最大最小值，都是对应的数值而非下标。] 

- [ $tl,tr$ 是在确定了当前的上界之后，也就是必须包含这个 $y$ 的值，并且他为最上面的那一个时，下界的范围。而此时每增加一个新的下界那么答案都可以增加。]  
## 代码
双指针的实现
```c++
#include<bits/stdc++.h>
#define endl '\n'
#define fi first
#define se second

using namespace std;

typedef long long ll;
typedef pair<int,int> pii;

const int N=210;

int n;
pii a[N]; 

int res=0;//重复计算点对计数 
int ans=0;//计算答案 

set<int> s;
 
void solve(){
	for(int i=1;i<n;i++){
		s.clear();
		s.insert(a[i].se);//x,y都各不相同。 
		for(int j=i+1;j<=n;j++){
			s.insert(a[j].se);
			if(abs(a[j].fi-a[i].fi)<abs(a[j].se-a[i].se)) continue;
			
			int len=a[j].fi-a[i].fi;
			
			int maxl=min(a[i].se,a[j].se); 
			int minl=max(a[i].se,a[j].se)-len;
			int minr=max(a[i].se,a[j].se);
			int maxr=min(a[i].se,a[j].se)+len;
			
			//maxy,miny表示的是此时正方形下界的y的移动范围 
			
			vector<int> p(s.begin(),s.end());
			int siz=p.size();
			int l=0,r=-1;
			
			while(r+1<siz&&p[r+1]<minr) r++;
			r++;
			
			while(l<siz&&p[l]<minl) l++;
			
			for(;r<siz&&p[r]<=maxr;r++){
				int tl=max(p[r]-len,minl);
				int tr;
				if(r==siz-1) tr=maxl;
				else tr=min(p[r+1]-len-1,maxl);
				while(l<len&&p[l]<tl) l++;//去掉不可能的下界 
				ans++;//找到了最远的满足条件的下界，答案+1 
				if(p[r]-p[l]==len){
					res++;//去重
					//需要上界下界都在边线上 
				}
				while(l+1<len&&p[l]<tr){
					//这里的上下界绝对不可能在边线上所以无需去重 
					l++;
					ans++;
				}
			}
		}	
	}
}//end

int main(){
	
	freopen("genetics.in","r",stdin);
	freopen("genetics.out","w",stdout);
	
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	
	cin>>n;
	
	ans+=n+1;//空集和只有一个时的情况 
	
	for(int i=1;i<=n;i++) {
		int x,y;
		cin>>x>>y;
		a[i]={x,y};
	}
	
	sort(a+1,a+n+1);
	solve();
	
	for(int i=1;i<=n;i++){
		swap(a[i].fi,a[i].se);
	}
	
	sort(a+1,a+n+1);
	solve();
	
	cout<<ans-res/2<<endl;
	
	return 0;
}//end
```
