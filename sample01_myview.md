[app/java/com.xxxxxxx/MyView.java - クラス内]

    public MyView(Context context) {
        super(context);
    }

    @Override
    protected void onDraw(Canvas canvas) {
        super.onDraw(canvas);

        canvas.drawColor(Color.argb(255, 80, 116, 62));
        Paint paint = new Paint();
        paint.setColor(Color.WHITE);
        canvas.drawCircle(100, 100, 100, paint);
    }
