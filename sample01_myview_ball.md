    int x = 100;
    int y = 100;
    int x増分 = 1;
    int y増分 = 1;

    public MyView(Context context) {
        super(context);
    }

    @Override
    protected void onDraw(Canvas canvas) {
        super.onDraw(canvas);

        canvas.drawColor(Color.argb(255, 80, 116, 62));
        Paint paint = new Paint();
        paint.setColor(Color.WHITE);
//        canvas.drawCircle(100, 100, 100, paint);
        canvas.drawCircle(x, y, 100,  paint);

        // 境界処理
        if (x > this.getWidth()) {
            x増分 = -x増分;
        } else if (x < 0) {
            x増分 = -x増分;
        }
        if (y > this.getHeight()) {
            y増分 = -y増分;
        } else if (y < 0) {
            y増分 = -y増分;
        }

        x += x増分;
        y += y増分;
        invalidate();
