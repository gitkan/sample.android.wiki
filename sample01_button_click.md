[MainActivity.java - onCreate]

        // ボタンクリック時
        Button btn = (Button) findViewById(R.id.button);
        btn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                Button btn = (Button)v;
                 btn.setText("こんにちは");
                mPlayer.start();
            }
        });
