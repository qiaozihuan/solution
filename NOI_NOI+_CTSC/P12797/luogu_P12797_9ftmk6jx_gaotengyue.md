### Part 1 思路
考虑二分。

首先，我们先依次询问 $(0,0)$、$(1,1)$、$(0,0)$ 三个点，通过比较第二次与第三次的反馈字符串，确定出“Closer”、“Further”对应的两种方言。

接着，我们对 $x$ 坐标和 $y$ 坐标进行二分缩小范围：每次取当前区间中点，通过询问左下角与右下角点，并将返回结果与之前确定的“Closer”、“Further”比对，判断宝藏位于中点左侧还是右侧，不断收缩 $x$ 与 $y$ 的范围。在每一轮二分后，我们都会试探性询问当前左上顶点，进一步验证并收紧边界，直到 $x$、$y$ 区间都被缩小到唯一确定的整点，最终必然命中宝藏位置。
### Part 2 完整代码
```
#include<bits/stdc++.h>
using namespace std;
void in(string &s){
	getline(cin,s);
    if(s[s.size()-1]=='!'){
    	exit(0);
	}
}
int main()
{
	string n,c,f,a;
	cout<<"0 0\n";
    in(n);
    cout<<"1 1\n";
    in(c);
    cout<<"0 0\n";
    in(f);
    if(c==f){
        string a;
        cout<<"0 1\n";
        in(a);
        cout<<"1 0\n";
        in(a);
    }
    int l1=0,r1=1e6,l2=0,r2=1e6;
    while(1){
    	string t1,t2;
    	int mid1=(l1+r1)/2,mid2=(l2+r2)/2;
    	cout<<r1<<" "<<l2<<"\n";
        in(t1);
        cout<<r1<<" "<<r2<<"\n";
        in(t2);
        if(t1==c){
        	l1=mid1+1;
		}
        else if(t1==f){
        	r1=mid1;
		}
        else{
        	l1=r1=mid1;
		}
        if(t2==c){
        	l2=mid2+1;
		}
        else if(t2==f){
        	r2=mid2;
		}
        else{
        	l2=r2=mid2;
		}
        cout<<l1<<" "<<l2<<"\n";
        in(t2);
	}
	return 0;
}
```
### Part 3 完结撒花
[AC 记录](https://www.luogu.com.cn/record/267192750)。
