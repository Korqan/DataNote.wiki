# STEP
- setup
- map
- clear
# JAVA
1. `public void run(Mapper.Context context) throws Exception{`
2. `    this.setup(context);`
3. `    try{`
4. `         while(context.nextKeyValue()){this.map(context.getCurrentKey(), context.getCurrentValue(), context);}`
5. `    }finally{ this.clearup(context);}`
6. `}`
