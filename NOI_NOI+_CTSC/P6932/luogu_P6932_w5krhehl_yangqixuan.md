# 题目大意
我们需要选择 A 类点和 B 类点，其中 A 类点有 $m$ 个，B 类点有 $n$ 个，我们要计算以 A 类点为左下角和 B 类点右上角的矩形的面积的最大值。
# 思路分析
## 初始处理
如果一个 A 类点他的 $x$ 与 $y$ 都更少，那么他会有更好的点代替他。同理，B 类点 $x$ 和 $y$ 都更大，那他也不会被选择。因此，A 类点与 B 类点的 $y$ 都随着 $x$ 轴单调递减。所以我们需要剔除较差的选项，进行下一步操作。

!["图片丢失"](https://cdn.luogu.com.cn/upload/image_hosting/7m660haz.png?x-oss-process=image/resize,m_lfit,h_170,w_225)
## 答案计算
如果我们在得到递减的点后进行暴力枚举，时间复杂度为  $O(n^2)$，这样肯定会超时。

那有什么优化的方法呢？

设 $S_i$ 为图中 $i$ 号矩形面积，由图可知，若 $B_2$ 是 $A_1$ 的最优解，那么 $S_7+S_6<S_3$。由于 $S_7>0$，所以 $S_6<S_3$，转而可以得到 $S_6<S_3+S_2$。这样，我们可以得到结论，天数较早的生产者的最优解一定在天数较晚的左边，这一点可以使用分治剪枝实现。
   
那么，我们只需要分别对生产者和消费者排序，再去掉更差的选择，接着进行分治就行，时间复杂度 $O((n+m)\log m)$。
        
# code

~~~cpp

#include<iostream>
#include<algorithm>
#include<vector>
using namespace std;
const int maxn=5e5+10;
struct data{
	int value,day;
}sold[maxn],buy[maxn];
vector<data>Sold,Buy;
int n,m;
long long ans=0;
void solve(int l,int r,int L,int R){
	if(l>r)return;
	int mid=(l+r)/2;
	if(Buy[mid].day<=Sold[L].day){
		solve(mid+1,r,L,R);
		return;
	}
	int loc=L;
	for(int i=L;i<=R;i++){
		if(Buy[mid].day<Sold[i].day)continue;
		//cout<<(long long)(Buy[mid].value-Sold[i].value)*(long long)(Buy[mid].day-Sold[i].day)<<endl;
		ans=max(ans,(long long)(Buy[mid].value-Sold[i].value)*(long long)(Buy[mid].day-Sold[i].day));
		//cout<<ans<<' '<<mid<<' '<<i<<' '<<Buy[mid].value<<' '<<Buy[mid].day<<' '<<Sold[i].value<<' '<<Sold[i].day<<endl;
		if((long long)(Buy[mid].value-Sold[i].value)*(long long)(Buy[mid].day-Sold[i].day)>(long long)(Buy[mid].value-Sold[loc].value)*(long long)(Buy[mid].day-Sold[loc].day))loc=i;
	}
	solve(l,mid-1,L,loc);
	solve(mid+1,r,loc,R);
}
int main(){
	cin>>m>>n;
	for(int i=1;i<=m;i++)cin>>sold[i].value>>sold[i].day;
	for(int i=1;i<=n;i++)cin>>buy[i].value>>buy[i].day;
	sort(sold+1,sold+m+1,[&](data a,data b){return a.day!=b.day?a.day<b.day:a.value<b.value;});
	sort(buy+1,buy+n+1,[&](data a,data b){return a.day!=b.day?a.day<b.day:a.value>b.value;});
	Sold.push_back(sold[1]);
	for(int i=2;i<=m;i++){
		data last=Sold[Sold.size()-1];
		if(sold[i].day>=last.day&&sold[i].value>=last.value)continue;
		Sold.push_back(sold[i]);
	}
	Buy.push_back(buy[1]);
	for(int i=2;i<=n;i++){
		data last=Buy[Buy.size()-1];
		while(buy[i].day>=last.day&&buy[i].value>=last.value){
			Buy.pop_back();
			if(Buy.size()==0)break;
			last=Buy[Buy.size()-1];
		}
		Buy.push_back(buy[i]);
	}
	solve(0,Buy.size()-1,0,Sold.size()-1);
	cout<<ans;
} 

~~~
