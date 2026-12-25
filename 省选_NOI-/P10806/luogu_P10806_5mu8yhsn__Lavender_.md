通过二分进行转化，我们思考 `check` 函数如何实现。考虑 dp，设 $dp_{i,0/1}$ 表示第 $i$ 个喷水器向左（0）或向右（1）喷水时能碰喷到的最右边的花下标 +1，即在最优情况下喷不到的最左的花，然后进行分类讨论。具体见代码，自认为注释写的比较清晰。
```cpp
#include<iostream>
#include<algorithm>
#include<cstring>
#define int long long
using namespace std;
const int N=1e5+5;
int n,m,s[N],f[N],dp[N][2];//洒不到的最左边的花
pair<int,int>pre[N][2];//当前点是从哪里转移过来的
int getr(int x){//某个位置左边最靠右的花
	return upper_bound(f+1,f+m+1,x)-f;
}
void update(int i,int j,int val,int fi,int fj){//更新
	if(dp[i][j]>=val)	return;
	dp[i][j]=val;
	pre[i][j]={fi,fj};
}
bool check(int k){
	memset(dp,0,sizeof(dp));
	dp[0][1]=dp[0][0]=1;
	for(int i=1;i<=n;i++){
		//当前点左喷
		if(s[i]-k<=f[dp[i-1][0]])	update(i,0,getr(s[i]),i-1,0);//上一个点左喷够不到的点，当前点左喷要能够到，当前点左喷，所以当前点右边都喷不到
		if(i>1){//一定要有
			if(s[i]<s[i-1]+k){//这里是上一点右喷，该判断条件的意思是有转移价值，上一点右喷比当前点靠右
				if(s[i]-k<=f[dp[i-2][0]])	update(i,0,getr(s[i-1]+k),i-2,0);//上上个点左喷够不到的点当前点能够到，所以上一点就可以放心的右喷
				else if(s[i]-k<=f[dp[i-2][1]])	update(i,0,getr(s[i-1]+k),i-2,1);//同上，只不过上上个点右喷
			}
			else{//下面的条件意思是：上一个点右喷虽然不能比当前点靠右，但是与当前点左喷相交，没有喷不到的花，可以转移
				if(s[i]-k<=f[dp[i-1][1]])	update(i,0,getr(s[i]),i-1,1);
			}
		}
		//当前点右喷
		if(s[i]<=f[dp[i-1][0]])	update(i,1,getr(s[i]+k),i-1,0);//上一点喷不到的点都在当前点右侧，所以左侧点都能喷到，可以放心的右喷
		else if(s[i]<=f[dp[i-1][1]])	update(i,1,getr(s[i]+k),i-1,1);
    //同上，只不过为了pre数组的正确性区分上一点左喷还是右喷
	}
	if(dp[n][0]>m||dp[n][1]>m)	return true;//最后点左右喷都行
	else	return false;
}
string get_path(){
	if(dp[n][0]<=m&&dp[n][1]<=m)	return "";//不合法
	int idx,i=n;//末状态
	string ret="";
	if(dp[n][0]>m)	idx=0;
	else	idx=1;
	while(i>=1){
		if(idx)	ret+="R";//idx是1表示当前右喷
		else	ret+="L";
		pair<int,int>tmp=pre[i][idx];//上一个状态
		if(tmp.first==i-2)	ret+="R";//从i-2转移而来，表示i-1是放心右喷
		i=tmp.first,idx=tmp.second;
	}
	reverse(ret.begin(),ret.end());//反转
	return ret; 
}
signed main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++)	cin>>s[i];
	for(int i=1;i<=m;i++)	cin>>f[i];
	f[m+1]=1e18;
	int l=0,r=max(abs(f[m]-s[1]),abs(s[n]-f[1])),ans=-1;
	while(l<=r){//二分
		int mid=(l+r+1>>1);
		if(check(mid))	ans=mid,r=mid-1;
		else	l=mid+1;
	}
	if(ans==-1){
		cout<<ans;
		return 0;
	}
	check(ans);
	cout<<ans<<"\n"<<get_path();
	return 0;
}
```
