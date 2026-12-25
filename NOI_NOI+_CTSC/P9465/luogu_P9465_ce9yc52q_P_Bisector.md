思维训练题。啊？放正赛了？

# 正文

我们设计一些走法使得一旦机器人在箱子正下方就被“粘”住。

- 当你需要向左走的时候，改为 `>^<v<`。这个走法成立的条件是左侧，右侧，右上均没有箱子。

- 当你需要向右走的时候，改为 `<^>v>`。同理，右侧，左侧，左上不能有箱子。

- 向上是显然的。直接向上即可。

- 向下我们用不上，略去。

假设箱子在不在第一列，最后一行和最后一列。为了方便后续操作，我们假设右上角有可能是箱子。

我们首先走到左下角，然后正常右移，然后按照上文不断右移至倒数第二位。然后上移，然后按照上文不断左移至第二位，以此类推，不断走到第三行。

注意到右上角有可能是箱子，所以不能在第二行倒数第二列进行上文的左移，所以在第三行时不断向左回撤只第二列，然后上行在第二行上进行上文所述的右移，一直移动到最后一列。

注意到如果过程中机器出现在箱子正下方，箱子就会被“粘”住从而不进行后续移动。因此输出机器上方的坐标即可。

至于如何判断第一列，最后一行，最后一列是平凡的。先向下走 $n-1$ 步，再向右走 $m-1$ 步，再向上走 $n-2$ 步，若停留在第二行最后一列，则指定区域无箱子；在第一行最后一列，箱子在第一列；在最后一列不在前两行，箱子在机器人上方；在第二行不在最后一列，箱子在最后一行机器人右边一列。

::::info[代码如下：]
```cpp
#include<bits/stdc++.h>
#define B7 __int128
#define pb push_back
#define PLL pair<int,int>
#define U6 unsigned long long
#define f first
#define s second
#define Qin ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
using namespace std;void solve();void init();
void file(string s){freopen((s+".in").c_str(),"r",stdin);freopen((s+".out").c_str(),"w",stdout);}
int main(){Qin;init();int t,M=0;M?(cin>>t,0):t=1;while(t--)solve();return 0;}
#define int long long
const int inf=1e18,N_=100050,mod=998244353,P=1e9+7,N=1e6+50,N2=5050;
void init(){}
int n,m;
PLL precheck(){
	string s;
	for(int i=1;i<n;i++)s+='v';
	for(int i=1;i<m;i++)s+='>';
	for(int i=1;i<n-1;i++)s+='^';
	cout<<"? "<<s<<endl;
	PLL t;
	cin>>t.f>>t.s;
	return t;
}
void leftsolve(){
	string s;
	assert(0);
	for(int i=1;i<=n;i++){
		s+='v';
	}
	PLL t;
	cout<<"? "<<s<<endl;
	cin>>t.f>>t.s;
	cout<<"! "<<t.f+1<<" "<<0<<endl;
}
void normalsolve(){
	string pl=">^<v<",pr="<^>v>",pu="^",s;
	for(int i=1;i<n;i++)s+="v";
	s+=">";
	int p=1,tmp=1;
	for(int i=n-1;i>=1;i--){
		if(tmp==1){
			for(int j=1;j<m-2;j++){
				s+=pr;
			}
			p=m-2;
			tmp=0;
		}else{
			for(int j=m-2;j>1;j--){
				s+=pl;
			}
			p=1;
			tmp=1;
		}
		if(i==2){
			for(int i=p;i>1;i--){
				s+=pl;
			}
			p=tmp=1;
		}
		s+=pu;
	}
	s=s.substr(0,s.size()-1);
	for(int i=p;i<m;i++){
		s+=pr;
	}
	cout<<"? "<<s<<endl;
	PLL t;
	cin>>t.f>>t.s;
	cout<<"! "<<t.f-1<<" "<<t.s<<endl;
}
void solve(){
	cin>>n>>m;
	PLL p=precheck();
	if(p.f==1&&p.s==m-1){
		normalsolve();
	}else{
		if(p.s!=m-1){
			cout<<"! "<<n-1<<" "<<p.s+1<<endl;
		}else if(p.f==0){
			leftsolve();
		}else{
			cout<<"! "<<p.f-1<<" "<<m-1<<endl;
		}
	}
}
```
::::
