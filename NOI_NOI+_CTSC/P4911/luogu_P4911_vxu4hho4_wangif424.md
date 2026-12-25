## 前言

这是我的第一道造计算机题。

因为不了解相关原理，以及代码书写习惯，我的做法基本在主函数中实现。

## 做法

### 首先是堆栈，内存，寄存器和常量的处理。

- 对于寄存器和 `#line` 常量，我们我们对应开变量实现即可。

- 对于内存池，即为一个非常大的整形数组。

- 同理，我们用 `stack<pair<int,int> >` 模拟堆栈。

### 然后我们读入和存储语句，并做初步处理。

- 这道题的数据中不存在一行多个语句的情况。因此，我们可以将注释的行全部替换为 `NOP`。

- 对于声明函数的行，我们用一个 `map<string,int>` 记录函数对应的行。

### 接下来，我们先处理调用参数。

- 用一个 `int*gt(string)` 将读入串转化为变量对应指针，分类讨论寄存器，内存，寄存器访问内存，常量和数字。

- 前四种情况逐位判断字符即可。数字则可以开一个大数组，将数字存入数组，再返回对应位置的指针。

注：本蒟蒻因指针太差，在处理数字时返回了临时变量的指针，因此导致 `RE10pts`。

### 最后逐行处理语句。

利用 `string::substr(int,int)` 和 `string::find(char,int)` 可以将语句的关键字的参数分割开，利用 `gt(string)` 获取参数的指针，模拟操作。

对于函数操作，我们按照文档中等价的两种操作直接做即可。

观察到操作 $9$ 到操作 $25$ 的功能具有极大相似度，我们可以利用 `function` 存储对应数值操作，再在一个函数内统一做分割运算，可以极大精简代码，节省时间。

### 处理技巧汇总

指针，`string` 相关的 `STL`，`function`。

## 代码

```cpp
#include <bits/stdc++.h>
#define pii pair<int,int> 
using namespace std;
int n;
stack<pii > saddr;
int r1,r2,r3,r4,e1,e2,e3,e4,flag,val,ret,Line,line;
int ram[64*1024*1024],tmp[64*1024*1024],tot;
string con[50501];
map<string,int> funToLine;
int stringToInt(string s){
	int r=0;
	for(auto c:s){
		if(isdigit(c))r=r*10+(c^48);
	}
	return r;
}
int*gt(string name){
	if(name[0]=='%'){
		switch(name[1]){
			case 'r':{
				switch(name[2]){
					case '1':return &r1;
					case '2':return &r2;
					case '3':return &r3;
					case '4':return &r4;
					case 'e':return &ret;
				}
				break;
			}
			case 'e':{
				switch(name[2]){
					case '1':return &e1;
					case '2':return &e2;
					case '3':return &e3;
					case '4':return &e4;
				}
				break;
			}
			case 'f':{
				return &flag;
				break;
			}
			case 'v':{
				return &val;
				break;
			}
			case 'l':{
				return &Line;
				break;
			}
		}
	}else if(name[0]=='@'){
		if(name[1]=='%')return (ram+*gt(name.substr(1,name.size())));
		return (ram+stringToInt(name));
	}else if(name[0]=='#'){
		return &line;
	}else{
		tmp[++tot]=stringToInt(name);
		return &tmp[tot];
	}
	return tmp;
}
void gtn(int pos,string con,int*Non,int func(int x,int y)){
    pos++;
    int ed=con.find(' ',pos),a,b;
    a=*gt(con.substr(pos,ed-pos));
    pos=ed+1;
    ed=con.find(' ',pos);
    int siz=con.size();
    if(ed==string::npos)ed=siz;
    b=*gt(con.substr(pos,ed-pos));
    if(ed==siz){
        *Non=func(a,b);
    }else{
        ed++;
        *gt(con.substr(ed,siz-ed))=func(a,b);
    }
}
signed main(){
	cin >> n;getchar();
	line=1;
	for(int i=1;i<=n;i++){
		char c=getchar();
		while(*con[line].rbegin()!=';'){
			if(c=='['){
				int p=1;
				while(p){
					c=getchar();
					if(c=='[')p++;
					if(c==']') p--;
				}
				con[line]="nop;";
				while(c^'\n')c=getchar();
			}else if(c=='f'&&con[line].size()==0){
				string opt;
				cin >> opt;
				con[line]=c+opt;
				c=getchar();
			}else if(c=='$'&&con[line].at(0)=='f'){
				string opt;
				cin >> opt;
				con[line]=con[line]+c+opt;
				opt=opt.substr(0,opt.size()-1);
				funToLine[opt]=line;
				c=getchar();
			}else if(c=='u'&&con[line].size()==0){
				string opt;
				cin >> opt;
			}else con[line]=con[line]+c,c=getchar();
		}
		line++;
	}
	line=1;
	while(line<=n){
		int siz=con[line].size();
		int pos=con[line].find(' ');
		if(pos==string::npos)pos=siz-1;
		string opt=con[line].substr(0,pos);
		if(opt=="hlt")break;
		else if(opt=="nop")line++;
		else if(opt=="set"){
			pos++;
			int ed=con[line].find(' ',pos);
			int opd=*gt(con[line].substr(pos,min(siz-1,ed)-pos));
			*gt(con[line].substr(ed+1,siz-ed-2))=opd;
			line++;
		}else if(opt=="jmp"){
			pos++;
			line=Line+*gt(con[line].substr(pos,siz-pos));
		}else if(opt=="jif"){
			pos++;
			int ed=con[line].find(' ',pos);
			if(ed==string::npos)ed=siz-1;
			int del=*gt(con[line].substr(pos,ed-pos));
			bool ctl=0;
			if(ed!=siz-1)ctl=!!*gt(con[line].substr(ed+1,siz-ed-1));
			else ctl=flag;
			if(ctl)line=Line+del;
			else line++;
		}else if(opt=="call"){
			pos++;
			saddr.emplace(line+1,Line);
			line=*gt(con[line].substr(pos,siz-pos-1));
		}else if(opt=="ret"){
			int nxt;
			tie(nxt,Line)=saddr.top();
			saddr.pop();
			if((con[line])[3]==' ')ret=*gt(con[line].substr(4,siz-5));
			line=nxt;
		}else if(opt=="inv"){
            pos++;
            int ed=con[line].find(' ',pos);
            int *chg;
            if(ed==string::npos)chg=&val;
			else chg=gt(con[line].substr(ed+1,siz-1-ed));
            *chg=-val;
            line++;
        }else if(opt=="add"){
            gtn(pos,con[line],&val,[](int x,int y){return x+y;});
            line++;
        }else if(opt=="sub"){
            gtn(pos,con[line],&val,[](int x,int y){return x-y;});
            line++;
        }else if(opt=="mult"){
            gtn(pos,con[line],&val,[](int x,int y){return x*y;});
            line++;
        }else if(opt=="idiv"){
            gtn(pos,con[line],&val,[](int x,int y){return x/y;});
            line++;
        }else if(opt=="mod"){
            gtn(pos,con[line],&val,[](int x,int y){return x%y;});
            line++;
        }else if(opt=="lsft"){
            gtn(pos,con[line],&val,[](int x,int y){return x<<y;});
            line++;
        }else if(opt=="rsft"){
            gtn(pos,con[line],&val,[](int x,int y){return x>>y;});
            line++;
        }else if(opt=="band"){
            gtn(pos,con[line],&val,[](int x,int y){return x&y;});
            line++;
        }else if(opt=="bor"){
            gtn(pos,con[line],&val,[](int x,int y){return x|y;});
            line++;
        }else if(opt=="bxor"){
            gtn(pos,con[line],&val,[](int x,int y){return x^y;});
            line++;
        }else if(opt=="lgr"){
            gtn(pos,con[line],&flag,[](int x,int y){return (int)(x>y);});
            line++;
        }else if(opt=="lls"){
            gtn(pos,con[line],&flag,[](int x,int y){return (int)(x<y);});
            line++;
        }else if(opt=="lge"){
            gtn(pos,con[line],&flag,[](int x,int y){return (int)(x>=y);});
            line++;
        }else if(opt=="lle"){
            gtn(pos,con[line],&flag,[](int x,int y){return (int)(x<=y);});
            line++;
        }else if(opt=="leql"){
            gtn(pos,con[line],&flag,[](int x,int y){return (int)(x==y);});
            line++;
        }else if(opt=="land"){
            gtn(pos,con[line],&flag,[](int x,int y){return (int)(x&&y);});
            line++;
        }else if(opt=="lor"){
            gtn(pos,con[line],&flag,[](int x,int y){return (int)(x||y);});
            line++;
        }else if(opt=="rint"){
			pos++;
			if((con[line])[4]==';')cin >> val;
			else cin >> *gt(con[line].substr(pos,siz-pos));
			line++;
		}else if(opt=="rch"){
			pos++;
			char c;
			cin >> c;
			if((con[line])[3]==';')val=c;
			else*gt(con[line].substr(pos,siz-pos))=c;
			line++;
		}else if(opt=="wint"){
			pos++;
			if((con[line])[4]==';')cout << val;
			else cout << *gt(con[line].substr(pos,siz-pos));
			line++;
		}else if(opt=="wch"){
			pos++;
			if((con[line])[4]==';')cout << (char)val;
			else cout << (char)*gt(con[line].substr(pos,siz-pos));
			line++;
		}else if(opt=="function"){
			string name=con[line].substr(10,siz-11);
			Line=line++;
		}else if(opt=="callfunc"){
			string name=con[line].substr(10,siz-11);
			saddr.emplace(line+1,Line);
			line=funToLine[name];
		}
	}
    return 0;
}
```
